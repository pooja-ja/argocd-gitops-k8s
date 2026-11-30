# 🚀 ArgoCD — GitOps-K8s

> **A complete, hands-on ArgoCD repo** — from GitOps fundamentals to real-world, production-grade deployments on Kubernetes.

[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.35-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](https://kubernetes.io)
[![ArgoCD](https://img.shields.io/badge/ArgoCD-Stable-EF7B4D?style=flat-square&logo=argo&logoColor=white)](https://argo-cd.readthedocs.io)
[![kind](https://img.shields.io/badge/kind-v0.29+-326CE5?style=flat-square&logo=docker&logoColor=white)](https://kind.sigs.k8s.io)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

---

## 🗂️ Repository Structure

```
ArgoCD/
├── app/                    # Demo web application (Node.js + Docker)
│   ├── public/             # Static frontend (HTML, CSS, JS)
│   ├── server.js           # Express server
│   ├── package.json
│   ├── Dockerfile          # Multi-stage production build
│   └── k8s/                # Kubernetes manifests
│       ├── deployment.yaml # Kubernetes Deployment (2 replicas)
│       └── service.yaml    # Kubernetes Service (ClusterIP, port 3000)
├── argocd-app.yaml         # Declarative ArgoCD Application CRD (Demo App)
├── kind-cluster.yaml       # KinD cluster config (1 control + 1 worker)
├── prerequisite_install.md # Prerequisites install guide
├── argocd-install.sh       # One-shot setup script (cluster → ArgoCD → CLI → cluster add)
└── README.md
```

---

## 🛠️ Setup & Installation

**Step 1 — Install prerequisites** → [prerequiste_install.md](prerequiste_install.md)  
**Step 2 — Run the one-shot script** → [argocd-install.sh](argocd-install.sh)

```bash
# On your EC2 instance, after installing prerequisites:
git clone https://github.com/pooja-ja/argocd-gitops-k8s.git
cd argocd-gitops-k8s
chmod +x argocd-install.sh
./argocd-install.sh
```

The script automates:

| Step | Action |
|------|--------|
| 1 | Generate `kind-config.yaml` with EC2 private IP & API server port |
| 2 | Create KinD cluster (1 control-plane + 2 workers) |
| 3 | Prompt: choose **Helm** or **Manifest** install method |
| 4 | Install ArgoCD in the `argocd` namespace |
| 5 | Install the ArgoCD CLI (if not already present) |
| 6 | Wait for `argocd-server` deployment to be Available |
| 7 | Fetch & print initial admin password + access instructions |

> ⚠️ Edit `CLUSTER_NAME` and the `apiServerAddress` (EC2 private IP) at the top of the script before running.

---

## ➕ Add Cluster to ArgoCD

After the script runs, login to the CLI and register your KinD cluster with ArgoCD:

**1. Login to ArgoCD CLI**
```bash
argocd login <EC2_PUBLIC_IP>:8080 \
  --username admin \
  --password <password_from_script> \
  --insecure
```

**2. Check available kubeconfig contexts**
```bash
kubectl config get-contexts
```

**3. Add the cluster to ArgoCD**
```bash
argocd cluster add kind-argocd-cluster \
  --name argocd-cluster \
  --insecure
```
> Replace `kind-argocd-cluster` with the actual context name shown in the previous command.

**4. Verify the cluster is registered**
```bash
argocd cluster list
```

Expected output:
```
SERVER                          NAME             VERSION  STATUS
https://kubernetes.default.svc  in-cluster       v1.35    Successful
https://<kind-ip>:33893         argocd-cluster   v1.35    Successful
```

---

## 🚀 Deploy App via ArgoCD

### Option A — ArgoCD CLI

```bash
argocd app create argocd-demo \
  --repo https://github.com/pooja-ja/argocd-gitops-k8s.git \
  --path app/k8s \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default \
  --sync-policy automated \
  --auto-prune \
  --self-heal
```

Verify and sync:
```bash
argocd app list
argocd app get argocd-demo
argocd app sync argocd-demo   # only needed if not using auto-sync
```

---

### Option B — Declarative (GitOps way) ✅

Apply the `Application` CRD manifest directly to the cluster:

```bash
kubectl apply -f argocd-app.yaml
```
### Verify in ArgoCD UI

* Go to **ArgoCD UI → Applications**.
* You should see `argocd-demo`.
* Status should be **Synced** and **Healthy**.

  ![argocd-demo-app](images/1.jpeg)

  ![argocd-demo-app-inside](images/2.jpeg)

### Verify in Kubernetes

```bash
kubectl get pods -n default
kubectl get svc -n default
```

You should see:

* argocd-demo pods running.
* `argocd-demo-service` exposing port **3000**.

  ![argocd-demo-pod-svc](images/3.jpeg)

---

### Access the Argocd-demo App

1. Port-forward the service:

```bash
kubectl port-forward svc/argocd-demo-service 3000:3000 --address=0.0.0.0 &
```

2. Open inbound rule for port `3000` on your EC2 instance.

3. Access the app at:

```
http://<EC2-Public-IP>:3000
```

You should see your **Argocd-demo UI**.

  ![argocd-demo-ui](images/4.jpeg)

---
## Testing

### 1. Make a Change in Git

1. Edit `deployment.yml` → for example, increase replicas in the deployment manifest.
2. Commit & push:

```bash
git add .
git commit -m "Scale replicas"
git push origin main
```

#### Observe in ArgoCD

* ArgoCD will detect the change in Git.
* Since `syncPolicy.automated` is enabled, it will **auto-sync**.
* Verify:

```bash
kubectl get pods -n default
```

Now additional argocd-demo pods should be running.**Argocd-demo pods-terminal**. 

  ![extra-pods-terminal](images/5.jpeg)

  **Argocd-demo pods-terminal**. 
  ![extra-pods-ui](images/6.jpeg)

  
#### 2. Scale deployment manually

```bash
kubectl scale deployment argocd-demo --replicas=1 -n default
```

* Cluster now runs 1 replica, but Git + Application CRD define 2 (or 4, if you changed it above).
* ArgoCD detects drift → automatically scales it back.

Verify:

```bash
kubectl get pods -n default
```

ArgoCD restores the replica count to match Git.

  ![argocd-selfheal](images/7.jpeg)

---

ArgoCD will immediately pick it up and start syncing. Check status:
```bash
argocd app get argocd-demo
kubectl get pods -n default
kubectl get svc -n default
```

> 💡 The declarative approach is the **GitOps-native** way — the Application itself is stored in Git and applied once. From that point, every push to the `app/` path auto-syncs to the cluster.


The `/app` directory contains a modern Node.js static web app that covers ArgoCD & GitOps concepts visually. Use it to demonstrate deployments throughout.

```bash
# Run locally
cd app
npm install
node server.js
# → http://localhost:3000

# Build Docker image
docker build -t <your-dockerhub>/argocd-demo:v1.0.0 ./app
docker push <your-dockerhub>/argocd-demo:v1.0.0
```

---

## 🔗 Useful Links

| Resource | URL |
|----------|-----|
| ArgoCD Official Docs | https://argo-cd.readthedocs.io |
| ArgoCD GitHub | https://github.com/argoproj/argo-cd |
| kind Documentation | https://kind.sigs.k8s.io |
| OpenGitOps Specification | https://opengitops.dev |
| CNCF Argo Project Page | https://www.cncf.io/projects/argo |

---
## Destroy 

For complete destroy, you can directly deleter the cluster by using below command:

```bash
kind delete cluster --name argocd-cluster
```

---

