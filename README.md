# ⚙️ config-reloader-k8s

> A live configuration reloader running on Kubernetes. Change a ConfigMap with a single `kubectl` command and watch your running app respond instantly — no pod restarts, no redeployments. A focused project to understand how Kubernetes manages configuration and how applications can consume it dynamically.

![Status](https://img.shields.io/badge/status-in%20development-yellow)
![K3s](https://img.shields.io/badge/cluster-k3s-blue)
![Python](https://img.shields.io/badge/python-3.11-blue)
![ConfigMap](https://img.shields.io/badge/kubernetes-ConfigMap-326ce5)

---

## 📸 Screenshots

> _Coming soon — screenshots of the maintenance page toggling live, the ConfigMap edit in Lens, and the file watcher logs will be added here._

---

## 📖 What is this project?

**config-reloader-k8s** is a minimal web application that reads its configuration from a Kubernetes `ConfigMap` mounted as a file inside the pod. The app watches the file for changes and updates its behavior in real time — without restarting.

The concrete example is a maintenance mode toggle: a `ConfigMap` holds a `maintenance: "false"` value. When you run `kubectl edit configmap app-config` and flip it to `"true"`, the website immediately switches to a maintenance page. Flip it back, and the site comes back — all while the pod keeps running uninterrupted.

This project teaches one of the most important mental shifts in Kubernetes: **containers are not static**. Their configuration can change beneath them while they run, and well-designed apps should embrace that.

---

## 🏗️ Architecture

```
                  ┌─────────────────────────────────────────────┐
                  │                k3s cluster                   │
                  │                                              │
                  │  ┌──────────────────────────────────────┐   │
                  │  │              app pod                  │   │
                  │  │                                       │   │
                  │  │  ┌────────────┐   reads   ┌────────┐ │   │
                  │  │  │  FastAPI   │──────────▶│ /app/  │ │   │
                  │  │  │   app      │   every   │config  │ │   │
                  │  │  │            │  request  │.json   │ │   │
                  │  │  └────────────┘           └───┬────┘ │   │
                  │  │                               │       │   │
                  │  └───────────────────────────────┼───────┘   │
                  │                                  │ mounted    │
                  │                           ┌──────┴────────┐  │
                  │                           │   ConfigMap   │  │
                  │                           │  app-config   │  │
                  │                           │               │  │
                  │                           │  maintenance: │  │
                  │                           │    "false"    │  │
                  │                           └───────────────┘  │
                  │                                  ▲            │
                  │               kubectl edit cm app-config      │
                  │                                              │
                  │  Ingress (Traefik) → config-reloader.local   │
                  └─────────────────────────────────────────────┘
```

**How the reload works:**

1. The `ConfigMap` is mounted as a volume into the pod at `/app/config.json`
2. Kubernetes automatically syncs ConfigMap changes to the mounted file (within ~60 seconds by default, faster with lower `--sync-period`)
3. The app reads the file on every request — or uses a file watcher (`watchdog`) to detect changes immediately
4. No pod restart is needed at any point

---

## 🛠️ Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Cluster | **k3s** | Lightweight Kubernetes, low overhead |
| App | **FastAPI** (Python) | Simple request handling, easy file I/O |
| Config source | **Kubernetes ConfigMap** | Native k8s way to inject non-secret configuration |
| File watching | **watchdog** (Python) | Detects file changes and triggers callbacks without polling |
| Config format | **JSON** | Human-readable, trivial to parse in any language |
| External access | **Ingress (Traefik)** | Built into k3s |
| GUI | **Lens** | Kubernetes IDE for visual ConfigMap and Secret management |

---

## 📁 Project Structure

```
config-reloader-k8s/
├── app/
│   ├── main.py              # FastAPI app — reads config on each request
│   ├── config_watcher.py    # watchdog-based file change listener
│   └── Dockerfile
├── k8s/
│   ├── configmap.yaml       # ConfigMap with maintenance flag
│   ├── deployment.yaml      # Pod that mounts the ConfigMap as a volume
│   ├── service.yaml         # ClusterIP service
│   └── ingress.yaml         # Traefik Ingress — config-reloader.local
├── requirements.txt
└── README.md
```

---

## ⚙️ Concepts Covered

### ConfigMaps

A `ConfigMap` is a Kubernetes object that stores non-sensitive configuration data as key-value pairs. It decouples configuration from the container image — the same image can behave differently in dev, staging, and production simply by pointing to a different ConfigMap.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  config.json: |
    {
      "maintenance": "false",
      "maintenance_message": "We'll be back shortly."
    }
```

### Mounting a ConfigMap as a file

Instead of injecting config as environment variables (which are fixed at pod start), you mount the ConfigMap as a volume. Kubernetes projects each key as a file inside the pod. When the ConfigMap changes, Kubernetes updates the file on disk — the pod stays running.

```yaml
volumes:
  - name: app-config
    configMap:
      name: app-config

containers:
  - name: app
    volumeMounts:
      - name: app-config
        mountPath: /app/config.json
        subPath: config.json
```

### Reading config on every request vs. file watching

**Option A — read on every request:** the simplest approach. Every HTTP request opens `/app/config.json`, parses it, and uses the value. Zero delay, zero complexity. Slightly more I/O, but negligible for most apps.

```python
def get_config():
    with open("/app/config.json") as f:
        return json.load(f)
```

**Option B — file watcher with `watchdog`:** a background thread monitors the file and updates an in-memory variable when the file changes. Slightly more complex but more efficient for high-traffic apps, and gives you the ability to react to changes with custom logic (logging, cache invalidation, etc.).

### Why not environment variables?

Environment variables are read once at pod startup and cannot change without a restart. Mounted ConfigMap files can be updated by Kubernetes at runtime. This distinction is fundamental: for truly dynamic configuration, you need file mounts.

### Lens

Lens is a desktop IDE for Kubernetes that gives you a visual interface to browse, edit, and compare ConfigMaps and Secrets across namespaces and clusters. During development it is especially useful to see exactly when the ConfigMap update propagates to the mounted file inside the pod, without running multiple terminal commands.

---

## 🚀 Deployment Walkthrough

### Prerequisites

- k3s installed and running
- `kubectl` configured

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/config-reloader-k8s.git
cd config-reloader-k8s
```

### 2. Apply the ConfigMap

```bash
kubectl apply -f k8s/configmap.yaml
kubectl get configmap app-config -o yaml
```

### 3. Build and load the image

```bash
docker build -t config-reloader:latest ./app
docker save config-reloader:latest | k3s ctr images import -
```

### 4. Deploy the app

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

Verify the ConfigMap is correctly mounted inside the pod:

```bash
POD=$(kubectl get pods -l app=config-reloader -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it $POD -- cat /app/config.json
```

### 5. Configure Ingress

```bash
kubectl apply -f k8s/ingress.yaml
```

Add to `/etc/hosts`:

```
<server-IP>  config-reloader.local
```

Open `http://config-reloader.local` — you should see the normal page.

### 6. The fire test — live reload

Enable maintenance mode without touching the pod:

```bash
kubectl edit configmap app-config
# Change "maintenance": "false" → "maintenance": "true"
# Save and exit (:wq in vim)
```

Wait a few seconds (Kubernetes syncs mounted ConfigMaps within ~10–60s), then refresh the browser. The maintenance page appears — no pod restart occurred:

```bash
# Confirm the pod was never restarted
kubectl get pods -l app=config-reloader
# RESTARTS column should still be 0
```

Disable maintenance mode:

```bash
kubectl patch configmap app-config \
  --type merge \
  -p '{"data":{"config.json":"{\"maintenance\":\"false\"}"}}'
```

Or apply the original file again:

```bash
kubectl apply -f k8s/configmap.yaml
```

### 7. (Optional) Speed up ConfigMap sync

By default, Kubernetes syncs ConfigMap volume mounts every 60 seconds. For faster updates during development, restart k3s with a lower sync period or add this annotation to your pod:

```yaml
# In the deployment, set a low kubelet sync period
# Alternatively, force immediate propagation by reading on every request (Option A)
```

Using the `watchdog` approach (Option B), your app reacts the moment the file changes on disk — regardless of sync delay.

---

## 🔌 App Behavior

| Config value | What the user sees |
|---|---|
| `"maintenance": "false"` | Normal application page |
| `"maintenance": "true"` | Maintenance page with the configured message |

The app reads `/app/config.json` on every request (or reacts to file changes via watchdog). No cache, no restart — just a file read.

---

## 🔍 Useful Commands

```bash
# View the current ConfigMap
kubectl get configmap app-config -o yaml

# Edit it interactively
kubectl edit configmap app-config

# Patch a single value from the terminal
kubectl patch configmap app-config \
  --type merge \
  -p '{"data":{"config.json":"{\"maintenance\":\"true\"}"}}'

# Watch the file change inside the pod in real time
kubectl exec -it <pod-name> -- watch -n 1 cat /app/config.json

# Confirm no restarts happened
kubectl get pods -l app=config-reloader

# Describe the pod to verify the volume mount
kubectl describe pod <pod-name> | grep -A 10 Mounts
```

---

## 🗺️ Roadmap

- [ ] ConfigMap with `maintenance` flag in JSON format
- [ ] Deployment that mounts the ConfigMap as `/app/config.json`
- [ ] App reads config on every request (Option A — simple)
- [ ] Maintenance page rendered based on config value
- [ ] Fire test — toggle maintenance mode without restarting the pod
- [ ] File watcher with `watchdog` for instant reload (Option B — advanced)
- [ ] Traefik Ingress for `config-reloader.local`
- [ ] Multiple config keys (maintenance message, theme color, feature flags)
- [ ] Lens setup and walkthrough for visual ConfigMap editing
- [ ] Secret mounting — same pattern applied to sensitive values
- [ ] Auto-rollout on ConfigMap change using a checksum annotation

---

## 📚 Resources

- [Kubernetes ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [ConfigMaps as mounted volumes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/#populate-a-volume-with-data-stored-in-a-configmap)
- [ConfigMap update propagation to pods](https://kubernetes.io/docs/concepts/configuration/configmap/#mounted-configmaps-are-updated-automatically)
- [watchdog — Python file system events](https://python-watchdog.readthedocs.io/en/stable/)
- [Lens — Kubernetes IDE](https://k8slens.dev/)
- [12-Factor App — Config](https://12factor.net/config) _(the philosophy behind externalizing configuration)_
- [Reloader — auto-rollout on ConfigMap changes](https://github.com/stakater/Reloader) _(advanced: trigger rolling restarts automatically)_
- [FastAPI Documentation](https://fastapi.tiangolo.com/)

---

## 👤 Author

Personal project for learning dynamic configuration, ConfigMaps, and live reloading in Kubernetes.

> _"A well-designed app should be able to change its mind without losing its state."_
