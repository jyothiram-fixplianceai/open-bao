# Centralized OpenBao Setup with Cross-Cluster Secret Injection

## Architecture Overview

```
┌─────────────────────────────────┐
│   Centralized OpenBao Server    │
│   (Cluster A or Standalone VM)  │
│   - Stores all secrets           │
│   - Handles authentication       │
│   - Accessible via network       │
└────────────┬────────────────────┘
             │
             │ HTTPS (8200)
             │
    ┌────────┴─────────┐
    │                  │
┌───▼──────────┐  ┌───▼──────────┐
│  Cluster B   │  │  Cluster C   │
│  (App Pods)  │  │  (App Pods)  │
│  + Agent     │  │  + Agent     │
│  Injector    │  │  Injector    │
└──────────────┘  └──────────────┘
```

---

## Part 1: Install Centralized OpenBao Server

### Option A: Kubernetes Deployment (Recommended for Production)

#### 1. Add OpenBao Helm Repository

```bash
helm repo add openbao https://openbao.github.io/openbao-helm
helm repo update
```

#### 2. Create Namespace

```bash
kubectl create namespace openbao-system
```

#### 3. Create Values File for Single Replica Setup

```yaml
# openbao-values.yaml
global:
  enabled: true
  tlsDisable: false  # Enable TLS for production

server:
  enabled: true
  
  # Single replica configuration
  standalone:
    enabled: true
    config: |
      ui = true
      
      listener "tcp" {
        tls_disable = 0
        address = "[::]:8200"
        cluster_address = "[::]:8201"
        tls_cert_file = "/openbao/tls/tls.crt"
        tls_key_file  = "/openbao/tls/tls.key"
      }
      
      storage "file" {
        path = "/openbao/data"
      }
      
      service_registration "kubernetes" {}

  # Persistent volume for data
  dataStorage:
    enabled: true
    size: 10Gi
    storageClass: null  # Use default storage class
    accessMode: ReadWriteOnce

  # Resource limits
  resources:
    requests:
      memory: 256Mi
      cpu: 250m
    limits:
      memory: 512Mi
      cpu: 500m

  # Ingress disabled - will create separate Traefik IngressRoute
  ingress:
    enabled: false

  # Service type - ClusterIP for use with Traefik Ingress
  service:
    type: ClusterIP
    port: 8200

ui:
  enabled: true
```

#### 4. Install OpenBao

```bash
helm install openbao openbao/openbao \
  --namespace openbao-system \
  --values openbao-values.yaml
```

#### 4a. Create Traefik IngressRoute for OpenBao

```bash
# Create IngressRoute with TLS
cat <<EOF | kubectl apply -f -
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: openbao-https
  namespace: openbao-system
spec:
  entryPoints:
    - websecure
  routes:
    - match: Host(\`openbao.example.com\`)
      kind: Rule
      services:
        - name: openbao
          port: 8200
          scheme: https
          serversTransport: openbao-transport
  tls:
    certResolver: letsencrypt
    # Or use existing secret:
    # secretName: openbao-tls
---
# ServersTransport to handle OpenBao's self-signed cert
apiVersion: traefik.io/v1alpha1
kind: ServersTransport
metadata:
  name: openbao-transport
  namespace: openbao-system
spec:
  serverName: openbao.example.com
  insecureSkipVerify: true  # Only if using self-signed certs
  # For production with proper certs, use:
  # rootCAsSecrets:
  #   - openbao-ca-cert
---
# Optional: HTTP to HTTPS redirect
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: openbao-http
  namespace: openbao-system
spec:
  entryPoints:
    - web
  routes:
    - match: Host(\`openbao.example.com\`)
      kind: Rule
      services:
        - name: openbao
          port: 8200
      middlewares:
        - name: redirect-https
---
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: redirect-https
  namespace: openbao-system
spec:
  redirectScheme:
    scheme: https
    permanent: true
EOF
```

#### 4b. (Alternative) Simple IngressRoute without TLS passthrough

If OpenBao is configured with `tls_disable = 1`:

```yaml
apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: openbao-https
  namespace: openbao-system
spec:
  entryPoints:
    - websecure
  routes:
    - match: Host(`openbao.example.com`)
      kind: Rule
      services:
        - name: openbao
          port: 8200
  tls:
    certResolver: letsencrypt
```

And update OpenBao values to disable TLS (Traefik handles it):

```yaml
# openbao-values.yaml (TLS disabled version)
global:
  enabled: true
  tlsDisable: true  # Traefik handles TLS

server:
  enabled: true
  standalone:
    enabled: true
    config: |
      ui = true
      
      listener "tcp" {
        tls_disable = 1
        address = "[::]:8200"
        cluster_address = "[::]:8201"
      }
      
      storage "file" {
        path = "/openbao/data"
      }
  
  service:
    type: ClusterIP  # Don't need LoadBalancer with Ingress
    port: 8200
```

#### 5. Initialize and Unseal OpenBao

```bash
# Wait for pod to be ready
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=openbao -n openbao-system --timeout=300s

# Get pod name
POD_NAME=$(kubectl get pod -l app.kubernetes.io/name=openbao -n openbao-system -o jsonpath='{.items[0].metadata.name}')

# Initialize OpenBao
kubectl exec -n openbao-system $POD_NAME -- openbao operator init \
  -key-shares=5 \
  -key-threshold=3 \
  -format=json > openbao-init-keys.json

# IMPORTANT: Save openbao-init-keys.json securely!

# Extract unseal keys and root token
UNSEAL_KEY_1=$(jq -r '.unseal_keys_b64[0]' openbao-init-keys.json)
UNSEAL_KEY_2=$(jq -r '.unseal_keys_b64[1]' openbao-init-keys.json)
UNSEAL_KEY_3=$(jq -r '.unseal_keys_b64[2]' openbao-init-keys.json)
ROOT_TOKEN=$(jq -r '.root_token' openbao-init-keys.json)

# Unseal OpenBao
kubectl exec -n openbao-system $POD_NAME -- openbao operator unseal $UNSEAL_KEY_1
kubectl exec -n openbao-system $POD_NAME -- openbao operator unseal $UNSEAL_KEY_2
kubectl exec -n openbao-system $POD_NAME -- openbao operator unseal $UNSEAL_KEY_3

# Verify status
kubectl exec -n openbao-system $POD_NAME -- openbao status
```

#### 6. Configure OpenBao Access

```bash
# Access via Traefik ingress
export OPENBAO_ADDR="https://openbao.example.com"

# Or for local testing via port-forward
kubectl port-forward -n openbao-system svc/openbao 8200:8200
export OPENBAO_ADDR="https://localhost:8200"

# Login with root token
openbao login $ROOT_TOKEN

# Verify connection
openbao status
```

### Option B: Standalone VM/Server Deployment

```bash
# Download OpenBao
wget https://github.com/openbao/openbao/releases/download/v2.0.0/openbao_2.0.0_linux_amd64.tar.gz
tar -xzf openbao_2.0.0_linux_amd64.tar.gz
sudo mv bao /usr/local/bin/openbao

# Create config file
sudo mkdir -p /etc/openbao.d
sudo cat > /etc/openbao.d/config.hcl <<EOF
ui = true

listener "tcp" {
  address     = "0.0.0.0:8200"
  tls_disable = 0
  tls_cert_file = "/etc/openbao.d/tls/cert.pem"
  tls_key_file  = "/etc/openbao.d/tls/key.pem"
}

storage "raft" {
  path    = "/opt/openbao/data"
  node_id = "node1"
}

api_addr = "https://your-server-ip:8200"
cluster_addr = "https://your-server-ip:8201"
EOF

# Create systemd service
sudo cat > /etc/systemd/system/openbao.service <<EOF
[Unit]
Description=OpenBao
Documentation=https://openbao.org/docs/
Requires=network-online.target
After=network-online.target

[Service]
User=openbao
Group=openbao
ExecStart=/usr/local/bin/openbao server -config=/etc/openbao.d/config.hcl
ExecReload=/bin/kill --signal HUP $MAINPID
KillMode=process
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

# Start service
sudo systemctl enable openbao
sudo systemctl start openbao

# Initialize
openbao operator init
```

---

## Part 2: Configure Authentication for Remote Clusters

We'll use **Kubernetes Auth Method** for secure pod authentication.

### 1. Enable Kubernetes Auth for Each Remote Cluster

```bash
# Login to OpenBao
export OPENBAO_ADDR="https://openbao.example.com"
openbao login $ROOT_TOKEN

# Enable Kubernetes auth for cluster B
openbao auth enable -path=kubernetes-cluster-b kubernetes

# Enable Kubernetes auth for cluster C
openbao auth enable -path=kubernetes-cluster-c kubernetes
```

### 2. Configure Kubernetes Auth for Cluster B

```bash
# From Cluster B, get the required information
kubectl config use-context cluster-b

# Get Kubernetes CA certificate
K8S_CA_CERT=$(kubectl config view --raw --minify --flatten \
  -o jsonpath='{.clusters[].cluster.certificate-authority-data}' | base64 -d)

# Get Kubernetes API server URL
K8S_HOST=$(kubectl config view --raw --minify --flatten \
  -o jsonpath='{.clusters[].cluster.server}')

# Create a service account for OpenBao in cluster B
kubectl create namespace openbao-agent
kubectl create serviceaccount openbao-auth -n openbao-agent

# Create ClusterRoleBinding for token review
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: openbao-auth-delegator
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: system:auth-delegator
subjects:
- kind: ServiceAccount
  name: openbao-auth
  namespace: openbao-agent
EOF

# Get the service account token
kubectl apply -f - <<EOF
apiVersion: v1
kind: Secret
metadata:
  name: openbao-auth-token
  namespace: openbao-agent
  annotations:
    kubernetes.io/service-account.name: openbao-auth
type: kubernetes.io/service-account-token
EOF

TOKEN_REVIEWER_JWT=$(kubectl get secret openbao-auth-token -n openbao-agent \
  -o jsonpath='{.data.token}' | base64 -d)

# Configure OpenBao with cluster B details
openbao write auth/kubernetes-cluster-b/config \
  token_reviewer_jwt="$TOKEN_REVIEWER_JWT" \
  kubernetes_host="$K8S_HOST" \
  kubernetes_ca_cert="$K8S_CA_CERT" \
  disable_local_ca_jwt=true
```

### 3. Repeat for Cluster C

```bash
kubectl config use-context cluster-c

# Repeat the same steps as above for cluster C
# Use path: auth/kubernetes-cluster-c/config
```

---

## Part 3: Create Secrets and Policies

### 1. Enable KV Secrets Engine

```bash
openbao secrets enable -path=secret kv-v2
```

### 2. Create Sample Secrets

```bash
# Database credentials
openbao kv put secret/database/config \
  username="db-user" \
  password="super-secret-password" \
  host="postgres.example.com"

# API keys
openbao kv put secret/api/keys \
  api_key="your-api-key" \
  api_secret="your-api-secret"

# Application config
openbao kv put secret/myapp/config \
  environment="production" \
  debug="false" \
  feature_flags='{"new_ui": true}'
```

### 3. Create Policy for Applications

```bash
cat > myapp-policy.hcl <<EOF
# Read database credentials
path "secret/data/database/config" {
  capabilities = ["read"]
}

# Read API keys
path "secret/data/api/keys" {
  capabilities = ["read"]
}

# Read application config
path "secret/data/myapp/config" {
  capabilities = ["read"]
}
EOF

openbao policy write myapp-policy myapp-policy.hcl
```

### 4. Create Role Binding for Cluster B

```bash
# Create role for pods in cluster B
openbao write auth/kubernetes-cluster-b/role/myapp \
  bound_service_account_names=myapp \
  bound_service_account_namespaces=default \
  policies=myapp-policy \
  ttl=24h
```

### 5. Create Role Binding for Cluster C

```bash
# Create role for pods in cluster C
openbao write auth/kubernetes-cluster-c/role/myapp \
  bound_service_account_names=myapp \
  bound_service_account_namespaces=production \
  policies=myapp-policy \
  ttl=24h
```

---

## Part 4: Install Agent Injector in Remote Clusters

### Install in Cluster B

```bash
kubectl config use-context cluster-b

# Add OpenBao Helm repo (if not already added)
helm repo add openbao https://openbao.github.io/openbao-helm
helm repo update

# Create values file for agent injector
cat > agent-injector-values.yaml <<EOF
injector:
  enabled: true
  
  # Point to centralized OpenBao
  externalVaultAddr: "https://openbao.example.com"
  
  # Auth path for this cluster
  authPath: "auth/kubernetes-cluster-b"
  
  # Resource limits
  resources:
    requests:
      memory: 128Mi
      cpu: 50m
    limits:
      memory: 256Mi
      cpu: 100m

  # Agent image
  agentImage:
    repository: "openbao/openbao"
    tag: "2.0.0"

# Disable server since we're using external OpenBao
server:
  enabled: false
EOF

# Install agent injector
helm install openbao-agent openbao/openbao \
  --namespace openbao-agent \
  --create-namespace \
  --values agent-injector-values.yaml
```

### Install in Cluster C

```bash
kubectl config use-context cluster-c

# Create values file (different auth path)
cat > agent-injector-values.yaml <<EOF
injector:
  enabled: true
  externalVaultAddr: "https://openbao.example.com"
  authPath: "auth/kubernetes-cluster-c"
  
  resources:
    requests:
      memory: 128Mi
      cpu: 50m
    limits:
      memory: 256Mi
      cpu: 100m

  agentImage:
    repository: "openbao/openbao"
    tag: "2.0.0"

server:
  enabled: false
EOF

helm install openbao-agent openbao/openbao \
  --namespace openbao-agent \
  --create-namespace \
  --values agent-injector-values.yaml
```

---

## Part 5: Deploy Application with Secret Injection

### Cluster B Example

```bash
kubectl config use-context cluster-b

# Create service account
kubectl create serviceaccount myapp -n default

# Deploy application with annotations
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: myapp
  namespace: default
  annotations:
    openbao.openbao.org/agent-inject: "true"
    openbao.openbao.org/role: "myapp"
    openbao.openbao.org/agent-inject-secret-database: "secret/data/database/config"
    openbao.openbao.org/agent-inject-secret-api: "secret/data/api/keys"
    openbao.openbao.org/agent-inject-secret-config: "secret/data/myapp/config"
    
    # Custom template for database credentials
    openbao.openbao.org/agent-inject-template-database: |
      {{- with secret "secret/data/database/config" -}}
      export DB_USERNAME="{{ .Data.data.username }}"
      export DB_PASSWORD="{{ .Data.data.password }}"
      export DB_HOST="{{ .Data.data.host }}"
      {{- end }}
    
    # JSON format for API keys
    openbao.openbao.org/agent-inject-template-api: |
      {{- with secret "secret/data/api/keys" -}}
      {
        "api_key": "{{ .Data.data.api_key }}",
        "api_secret": "{{ .Data.data.api_secret }}"
      }
      {{- end }}
spec:
  serviceAccountName: myapp
  containers:
  - name: app
    image: nginx:alpine
    command: ["/bin/sh"]
    args:
      - -c
      - |
        echo "Starting application..."
        echo "Secrets are mounted at /openbao/secrets/"
        ls -la /openbao/secrets/
        echo "---"
        cat /openbao/secrets/database
        echo "---"
        tail -f /dev/null
EOF
```

### Deployment Example (Production Ready)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
      annotations:
        openbao.openbao.org/agent-inject: "true"
        openbao.openbao.org/role: "myapp"
        openbao.openbao.org/agent-inject-secret-config: "secret/data/myapp/config"
        
        # Template to create environment file
        openbao.openbao.org/agent-inject-template-config: |
          {{- with secret "secret/data/myapp/config" -}}
          ENVIRONMENT={{ .Data.data.environment }}
          DEBUG={{ .Data.data.debug }}
          FEATURE_FLAGS={{ .Data.data.feature_flags }}
          {{- end }}
        
        # Inject database credentials
        openbao.openbao.org/agent-inject-secret-db: "secret/data/database/config"
        openbao.openbao.org/agent-inject-template-db: |
          {{- with secret "secret/data/database/config" -}}
          DATABASE_URL=postgresql://{{ .Data.data.username }}:{{ .Data.data.password }}@{{ .Data.data.host }}/mydb
          {{- end }}
    spec:
      serviceAccountName: myapp
      containers:
      - name: app
        image: your-app:latest
        env:
        - name: CONFIG_FILE
          value: /openbao/secrets/config
        - name: DB_CONFIG_FILE
          value: /openbao/secrets/db
        volumeMounts:
        - name: secrets
          mountPath: /openbao/secrets
          readOnly: true
      volumes:
      - name: secrets
        emptyDir:
          medium: Memory
```

---

## Part 6: Verification and Testing

### 1. Verify Agent Injection

```bash
# Check pod status
kubectl get pods -n default

# Verify secrets are injected
kubectl exec -it myapp -n default -- ls -la /openbao/secrets/

# View secret content (be careful in production!)
kubectl exec -it myapp -n default -- cat /openbao/secrets/database
```

### 2. Check Agent Logs

```bash
# View agent init container logs
kubectl logs myapp -c openbao-agent-init -n default

# View agent sidecar logs
kubectl logs myapp -c openbao-agent -n default
```

### 3. Test Secret Rotation

```bash
# Update secret in OpenBao
openbao kv put secret/database/config \
  username="db-user" \
  password="new-password" \
  host="postgres.example.com"

# Wait for agent to update (default: 5 minutes)
# Or restart pod to force update
kubectl delete pod myapp -n default
```

---

## Part 7: Advanced Configuration

### A. Secret Rotation with Annotations

```yaml
annotations:
  # Enable secret caching and automatic rotation
  openbao.openbao.org/agent-cache-enable: "true"
  openbao.openbao.org/agent-cache-use-auto-auth-token: "true"
  
  # Set renewal interval (default: 5m)
  openbao.openbao.org/secret-volume-path: "/openbao/secrets"
```

### B. Pre-populate Secrets (Init Container)

```yaml
annotations:
  openbao.openbao.org/agent-inject: "true"
  openbao.openbao.org/agent-pre-populate-only: "true"  # Only run in init
  openbao.openbao.org/role: "myapp"
  openbao.openbao.org/agent-inject-secret-config: "secret/data/myapp/config"
```

### C. Custom Agent Configuration

```yaml
annotations:
  openbao.openbao.org/agent-inject: "true"
  openbao.openbao.org/role: "myapp"
  
  # Custom agent configuration
  openbao.openbao.org/agent-extra-secret: |
    path "secret/data/additional/secret" {
      capabilities = ["read"]
    }
  
  # Limit agent resources
  openbao.openbao.org/agent-limits-cpu: "100m"
  openbao.openbao.org/agent-limits-mem: "128Mi"
  openbao.openbao.org/agent-requests-cpu: "50m"
  openbao.openbao.org/agent-requests-mem: "64Mi"
```

---
