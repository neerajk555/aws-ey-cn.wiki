# Prometheus + Grafana on Kubernetes (via Helm)
 
Since you already have **Kubernetes** and **Helm** on your Ubuntu VM, skip all the manual YAML — Helm installs a fully working Prometheus + Grafana stack in two commands. You only need to write YAML for the nginx pod (your app) and one small file telling Prometheus to scrape it.
 
## What you're installing
 
The **kube-prometheus-stack** Helm chart bundles:
- Prometheus (metrics database)
- Grafana (dashboards) — comes pre-wired to Prometheus, no manual data-source setup needed
- Prometheus Operator — lets you add scrape targets with a small `ServiceMonitor` file instead of editing Prometheus's config directly
---
 
## Step 1 — Install the stack with Helm
 
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
 
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace
```
 
Wait for everything to come up:
 
```bash
kubectl get pods -n monitoring
```
 
You should see pods like `monitoring-kube-prometheus-*`, `monitoring-grafana-*`, `monitoring-kube-state-metrics-*`, etc., all `Running`.
 
---
 
## Step 2 — Deploy nginx with a metrics sidecar
 
Plain nginx doesn't emit Prometheus-format metrics, so we add a small `nginx-prometheus-exporter` container in the same pod. It reads nginx's built-in status page and re-exposes it in a format Prometheus understands.
 
Save as `nginx.yaml`:
 
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-status-conf
  namespace: monitoring
data:
  status.conf: |
    server {
      listen 8080;
      location /stub_status {
        stub_status on;
        allow 127.0.0.1;
        deny all;
      }
    }
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  namespace: monitoring
  labels:
    app: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
            - containerPort: 8080
          volumeMounts:
            - name: status-conf
              mountPath: /etc/nginx/conf.d/status.conf
              subPath: status.conf
        - name: nginx-exporter
          image: nginx/nginx-prometheus-exporter:1.3.0
          args: ["--nginx.scrape-uri=http://localhost:8080/stub_status"]
          ports:
            - containerPort: 9113
              name: metrics
      volumes:
        - name: status-conf
          configMap:
            name: nginx-status-conf
---
apiVersion: v1
kind: Service
metadata:
  name: nginx
  namespace: monitoring
  labels:
    app: nginx
spec:
  selector:
    app: nginx
  ports:
    - name: http
      port: 80
    - name: metrics
      port: 9113
```
 
```bash
kubectl apply -f nginx.yaml
kubectl get pods -n monitoring -l app=nginx
```
 
---
 
## Step 3 — Tell Prometheus to scrape it
 
With the Helm-installed stack, you don't edit Prometheus's config file directly — you create a `ServiceMonitor`, and Prometheus Operator picks it up automatically.
 
Save as `nginx-servicemonitor.yaml`:
 
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: nginx
  namespace: monitoring
  labels:
    release: monitoring   # must match the Helm release name from Step 1
spec:
  selector:
    matchLabels:
      app: nginx
  endpoints:
    - port: metrics
      interval: 15s
```
 
```bash
kubectl apply -f nginx-servicemonitor.yaml
```
 
> The `release: monitoring` label is required — it's how the Prometheus Operator knows this ServiceMonitor belongs to your stack. If you installed Helm with a different release name (e.g. `helm install myprom ...` instead of `monitoring`), use that name here instead.
 
---
 
## Step 4 — Check it's working
 
```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```
 
Open `http://localhost:9090` → **Status → Targets** → look for `nginx` — it should show `UP`.
 
---
 
## Step 5 — Open Grafana
 
Get the auto-generated admin password:
 
```bash
kubectl get secret -n monitoring monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 -d
```
 
Port-forward and log in:
 
```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```
 
Open `http://localhost:3000` — username `admin`, password from the command above.
 
**Prometheus is already connected as a data source** — no setup needed.
 
### Add an nginx dashboard
 
**Dashboards → New → Import** → enter ID `12708` → select the `Prometheus` data source → **Import**.
 
---
 
## VS Code tips
 
1. Install the **Kubernetes** extension (Microsoft) and **YAML** extension (Red Hat) — the Kubernetes extension recognizes `ServiceMonitor` and other CRDs once the Prometheus Operator is installed.
2. Open your project folder containing `nginx.yaml` and `nginx-servicemonitor.yaml`.
3. Right-click either file → **Apply**, or use the integrated terminal (`` Ctrl+` ``).
4. Use the Kubernetes sidebar (namespace `monitoring`) to view pod logs and port-forward without leaving the editor.
---
 
## Troubleshooting
 
| Problem | Check |
|---|---|
| `nginx` target not showing in Prometheus at all | Confirm the `release: monitoring` label on the ServiceMonitor matches your Helm release name: `helm list -n monitoring` |
| Target shows but is "down" | `kubectl port-forward -n monitoring deploy/nginx 9113:9113` then `curl localhost:9113/metrics` — if this fails, the exporter sidecar is broken |
| Pod stuck `Pending`/`CrashLoopBackOff` | `kubectl describe pod <name> -n monitoring` — read the Events at the bottom |
| Forgot the Grafana password | Re-run the `kubectl get secret ... admin-password` command from Step 5 |
 
## Uninstalling
 
```bash
kubectl delete -f nginx-servicemonitor.yaml -f nginx.yaml
helm uninstall monitoring -n monitoring
kubectl delete namespace monitoring
```
