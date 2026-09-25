
Builds on the Helm-installed Prometheus/Grafana stack from before (release name `monitoring`, namespace `monitoring`). We're **not reinstalling anything** — just adding 3 new pods in their own namespace and pointing Prometheus at them.
 
## What you get at the end
 
One Grafana dashboard with 3 rows, each showing all 3 pods side by side:
1. **Traffic** — requests/sec per pod
2. **CPU usage** — per pod
3. **Pod status** — up/down per pod
> CPU and pod-status metrics need **zero extra setup** — kube-prometheus-stack already scrapes CPU (via cAdvisor) and pod status (via kube-state-metrics) for every pod in every namespace, automatically. The only new thing we need to wire up is **traffic**, because that's app-specific.
 
---
 
## Step 1 — Create the namespace and 3 pods
 
Each pod is nginx serving different content (so you can tell them apart in traffic), each with the same metrics-exporter sidecar pattern as before.
 
Save as `three-pods.yaml`:
 
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: demo-apps
---
# ---------- Shared nginx status config (used by all 3) ----------
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-status-conf
  namespace: demo-apps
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
# ---------- app1 ----------
apiVersion: v1
kind: ConfigMap
metadata:
  name: app1-content
  namespace: demo-apps
data:
  index.html: "<h1>Response from APP1</h1>"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app1
  namespace: demo-apps
  labels:
    app: app1
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app1
  template:
    metadata:
      labels:
        app: app1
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
            - name: content
              mountPath: /usr/share/nginx/html
        - name: exporter
          image: nginx/nginx-prometheus-exporter:1.3.0
          args: ["--nginx.scrape-uri=http://localhost:8080/stub_status"]
          ports:
            - containerPort: 9113
              name: metrics
      volumes:
        - name: status-conf
          configMap:
            name: nginx-status-conf
        - name: content
          configMap:
            name: app1-content
---
apiVersion: v1
kind: Service
metadata:
  name: app1
  namespace: demo-apps
  labels:
    app: app1
    group: demo-apps        # used by the ServiceMonitor below to find all 3 services
spec:
  selector:
    app: app1
  ports:
    - name: http
      port: 80
    - name: metrics
      port: 9113
---
# ---------- app2 ----------
apiVersion: v1
kind: ConfigMap
metadata:
  name: app2-content
  namespace: demo-apps
data:
  index.html: "<h1>Response from APP2</h1>"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app2
  namespace: demo-apps
  labels:
    app: app2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app2
  template:
    metadata:
      labels:
        app: app2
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
            - name: content
              mountPath: /usr/share/nginx/html
        - name: exporter
          image: nginx/nginx-prometheus-exporter:1.3.0
          args: ["--nginx.scrape-uri=http://localhost:8080/stub_status"]
          ports:
            - containerPort: 9113
              name: metrics
      volumes:
        - name: status-conf
          configMap:
            name: nginx-status-conf
        - name: content
          configMap:
            name: app2-content
---
apiVersion: v1
kind: Service
metadata:
  name: app2
  namespace: demo-apps
  labels:
    app: app2
    group: demo-apps
spec:
  selector:
    app: app2
  ports:
    - name: http
      port: 80
    - name: metrics
      port: 9113
---
# ---------- app3 ----------
apiVersion: v1
kind: ConfigMap
metadata:
  name: app3-content
  namespace: demo-apps
data:
  index.html: "<h1>Response from APP3</h1>"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app3
  namespace: demo-apps
  labels:
    app: app3
spec:
  replicas: 1
  selector:
    matchLabels:
      app: app3
  template:
    metadata:
      labels:
        app: app3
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
            - name: content
              mountPath: /usr/share/nginx/html
        - name: exporter
          image: nginx/nginx-prometheus-exporter:1.3.0
          args: ["--nginx.scrape-uri=http://localhost:8080/stub_status"]
          ports:
            - containerPort: 9113
              name: metrics
      volumes:
        - name: status-conf
          configMap:
            name: nginx-status-conf
        - name: content
          configMap:
            name: app3-content
---
apiVersion: v1
kind: Service
metadata:
  name: app3
  namespace: demo-apps
  labels:
    app: app3
    group: demo-apps
spec:
  selector:
    app: app3
  ports:
    - name: http
      port: 80
    - name: metrics
      port: 9113
```
 
```bash
kubectl apply -f three-pods.yaml
kubectl get pods -n demo-apps
```
 
Confirm each pod responds differently:
 
```bash
kubectl run curltest --rm -it --image=curlimages/curl -n demo-apps -- sh
# inside the shell:
curl app1
curl app2
curl app3
exit
```
 
---
 
## Step 2 — One ServiceMonitor to cover all 3 (for traffic)
 
This is the only new scrape config needed. It matches on the `group: demo-apps` label present on all 3 Services, so one file covers all of them — you don't need three separate ServiceMonitors.
 
Save as `demo-apps-servicemonitor.yaml`:
 
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: demo-apps
  namespace: demo-apps
  labels:
    release: monitoring   # must match your Helm release name
spec:
  namespaceSelector:
    matchNames:
      - demo-apps
  selector:
    matchLabels:
      group: demo-apps
  endpoints:
    - port: metrics
      interval: 15s
```
 
```bash
kubectl apply -f demo-apps-servicemonitor.yaml
```
 
---
 
## Step 3 — Generate some traffic (so the graphs aren't flat)
 
```bash
kubectl run loadtest --rm -it --image=curlimages/curl -n demo-apps -- sh -c \
  "while true; do curl -s app1 > /dev/null; curl -s app2 > /dev/null; curl -s app3 > /dev/null; sleep 1; done"
```
 
Leave this running in a separate terminal while you look at dashboards, then `Ctrl+C` to stop it.
 
---
 
## Step 4 — Verify Prometheus sees all 3
 
```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```
 
Open `http://localhost:9090` → **Status → Targets** → look for `demo-apps/demo-apps` — all 3 endpoints (app1, app2, app3) should show `UP`.
 
---
 
## Step 5 — Import the combined dashboard into Grafana
 
```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```
 
Open `http://localhost:3000` (login `admin` / password from `kubectl get secret -n monitoring monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 -d`).
 
Go to **Dashboards → New → Import** → click **Upload JSON file** (or paste into the box) → use the JSON below → select your `Prometheus` data source → **Import**.
 
```json
{
  "title": "Demo Apps: Traffic, CPU, Status",
  "timezone": "browser",
  "schemaVersion": 39,
  "version": 1,
  "refresh": "10s",
  "panels": [
    {
      "type": "timeseries",
      "title": "Traffic (requests/sec) per Pod",
      "gridPos": { "h": 8, "w": 24, "x": 0, "y": 0 },
      "targets": [
        {
          "expr": "sum by (pod) (rate(nginx_http_requests_total{namespace=\"demo-apps\"}[1m]))",
          "legendFormat": "{{pod}}"
        }
      ]
    },
    {
      "type": "timeseries",
      "title": "CPU Usage per Pod (cores)",
      "gridPos": { "h": 8, "w": 24, "x": 0, "y": 8 },
      "targets": [
        {
          "expr": "sum by (pod) (rate(container_cpu_usage_seconds_total{namespace=\"demo-apps\", container!=\"\", container!=\"POD\"}[1m]))",
          "legendFormat": "{{pod}}"
        }
      ]
    },
    {
      "type": "table",
      "title": "Pod Status",
      "gridPos": { "h": 8, "w": 24, "x": 0, "y": 16 },
      "targets": [
        {
          "expr": "kube_pod_status_phase{namespace=\"demo-apps\"} == 1",
          "format": "table",
          "instant": true
        }
      ],
      "transformations": [
        {
          "id": "organize",
          "options": {
            "excludeByName": {
              "Time": true,
              "__name__": true,
              "container": true,
              "endpoint": true,
              "instance": true,
              "job": true,
              "namespace": true,
              "service": true,
              "uid": true,
              "Value": true
            }
          }
        }
      ]
    }
  ]
}
```
 
### What each panel is querying
 
| Panel | Metric | Source |
|---|---|---|
| Traffic | `nginx_http_requests_total` | your nginx-exporter sidecars (via the ServiceMonitor you just added) |
| CPU usage | `container_cpu_usage_seconds_total` | cAdvisor, scraped automatically by kube-prometheus-stack — no config needed |
| Pod status | `kube_pod_status_phase` | kube-state-metrics, scraped automatically by kube-prometheus-stack — no config needed |
 
Note that CPU and status queries needed **no new ServiceMonitor** — they already work for any namespace the moment the pods exist, because kube-prometheus-stack watches the whole cluster by default.
 
---
 
## Troubleshooting
 
| Problem | Check |
|---|---|
| Traffic panel is empty | Confirm the ServiceMonitor's `release:` label matches your Helm release: `helm list -n monitoring` |
| CPU/status panels empty | `kubectl get pods -n demo-apps` — pods must exist and be `Running`; also confirm namespace spelling matches (`demo-apps`) in the dashboard queries |
| All 3 pods show as one line instead of 3 | Make sure `legendFormat` is `{{pod}}` in each panel, not left blank |
| ServiceMonitor exists but target not `UP` | `kubectl port-forward -n demo-apps deploy/app1 9113:9113` then `curl localhost:9113/metrics` to confirm the exporter itself works |
 
## Cleanup
 
```bash
kubectl delete -f demo-apps-servicemonitor.yaml -f three-pods.yaml
kubectl delete namespace demo-apps
```