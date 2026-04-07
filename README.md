# ⎈ Kubernetes — Interview Mastery App

A complete, production-grade Kubernetes interview preparation app. Built on your Docker & AWS CloudWatch foundation. One file, works offline, progress saved automatically.

---

## 🎯 Who Is This For?

- DevOps Engineers preparing for K8s interviews
- Production Support Engineers moving to Cloud/DevOps roles
- Developers who learned Docker and want to master K8s
- Anyone targeting: AWS EKS, GKE, AKS, or on-prem K8s roles
- Completion of: AWS CloudWatch → Docker & CI/CD → **Kubernetes** ✅

---

## 📅 5-Day Learning Path

| Day | Topic | Key Content |
|---|---|---|
| **Day 1** | K8s Basics | Architecture, Control Plane, Worker Nodes, kubectl |
| **Day 2** | Core Objects | Pod, Deployment, Service, Labels, Namespaces |
| **Day 3** | Networking | Ingress, HPA, DNS, Network Policies |
| **Day 4** | Storage & Config | PV, PVC, ConfigMap, Secrets, StatefulSet |
| **Day 5** ⭐ | Production K8s | AWS EKS, RBAC, Monitoring, CI/CD, Interview Q&A |

---

## 🔬 12 Practical Labs

| Lab | Title | Level |
|---|---|---|
| 1 | Install Minikube & First Cluster | Beginner |
| 2 | Deploy Your First Application | Beginner |
| 3 | Rolling Update & Rollback | Intermediate |
| 4 | Write Deployment YAML from Scratch | Intermediate |
| 5 | Services — ClusterIP & NodePort | Intermediate |
| 6 | ConfigMap & Secret in Practice | Intermediate |
| 7 | PersistentVolume & PVC | Advanced |
| 8 | HPA — Horizontal Pod Autoscaling | Advanced |
| 9 | Ingress with Nginx Controller | Advanced |
| 10 | StatefulSet with PostgreSQL | Advanced |
| 11 | RBAC — Create Dev Role | Expert |
| 12 | Full CI/CD → EKS Pipeline | Expert |

---

## ⚡ Daily Challenges (Mon–Fri)

| Day | Challenge | Points |
|---|---|---|
| Monday | Deploy with Zero Downtime | +80 XP |
| Tuesday | Pod is CrashLoopBackOff — Debug it | +80 XP |
| Wednesday | Configure HPA for Black Friday | +80 XP |
| Thursday | Debug Service Not Reachable | +80 XP |
| Friday | EKS Pod Failing — Production Debug | +100 XP |

---

## 📐 Architecture Diagrams (Unique Feature!)

5 complete diagrams you can draw in interviews:
1. Complete K8s Cluster Architecture
2. Pod Lifecycle & Deployment Flow
3. Traffic Flow: User → Pod
4. Storage Flow: PV, PVC, Pod
5. CI/CD → Kubernetes Full Pipeline

---

## 🎯 Key K8s Interview Lines — Memorize!

```
"Kubernetes is a container orchestration platform that automates 
deployment, scaling, self-healing, and management of containerized 
applications across a cluster of machines."

"Docker creates containers. Kubernetes orchestrates thousands of 
containers across many hosts. You need BOTH in production."

"When a pod crashes: kubectl logs <pod> --previous 
This shows logs from the crashed instance."

"For zero-downtime deployment: RollingUpdate strategy + 
readinessProbe ensures new pods are healthy before old ones removed."

"etcd is the cluster's database — stores all state. 
Back it up! AWS EKS manages etcd for you."
```

---

## ⎈ K8s Object Quick Reference

| Object | Use Case |
|---|---|
| Pod | Runs containers (testing only) |
| Deployment | Stateless apps with rolling updates |
| StatefulSet | Databases (MySQL, PostgreSQL, Kafka) |
| DaemonSet | One pod per node (logging, monitoring agents) |
| Job | Run-to-completion (batch, migrations) |
| CronJob | Scheduled tasks (backups, reports) |
| Service | Network access to pods |
| Ingress | HTTP routing + SSL termination |
| ConfigMap | App configuration (non-sensitive) |
| Secret | Passwords, API keys (sensitive) |
| PV + PVC | Persistent storage |
| HPA | Auto-scale based on CPU/memory |
| RBAC | Access control |
| Namespace | Environment isolation |

---

## 🚀 Publish to GitHub Pages

```bash
# 1. Create repo: kubernetes → Public
# 2. Delete old files from Downloads first!
# 3. Upload index.html + README.md
# 4. Settings → Pages → main → Save
# 5. Live at: https://padmaraman2000.github.io/kubernetes/
```

---

## 📱 Share on WhatsApp

```
⎈ Free Kubernetes Interview Prep!

✅ 5-Day complete course
✅ 70+ interview questions  
✅ 12 hands-on labs
✅ Architecture diagrams
✅ Daily challenges
✅ No download — open in browser

👉 https://padmaraman.github.io/kubernetes/
```

---

## 🔗 Your Complete Learning Path

```
✅ AWS CloudWatch → ✅ Docker & CI/CD → ✅ Kubernetes
                                              ↓
                                    Next: Terraform / Helm / Service Mesh
```

---

## 📁 Files

```
kubernetes/
├── index.html    ← Complete app
└── README.md     ← This file
```

---

**Complete all 3 apps → AWS CloudWatch + Docker + Kubernetes = You are DevOps Interview Ready! 🚀⎈🐳**
