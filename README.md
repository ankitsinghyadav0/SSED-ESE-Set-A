# Online Bookstore | Set A

Ankit Singh Yadav | 202401100300050 | [PR draft](PR.md)

[Original paper](EXAM.md) | [Local test output](evidence/local.txt)

The supplied link identifies the paper as AI316B. The accompanying message says AI310B. Verify the course code before submitting. Local checks used Vite, Express and PostgreSQL on Windows. The React production build passed. Registry publication, live Kubernetes, Prometheus and Grafana evidence are pending.

## Q1 | Build and deploy

Fork https://github.com/atindeRR/SSED-ESE-Set-A and clone your fork. Apply the supplied changes to a branch in that clone. Use a fresh lab cluster with a default StorageClass, permission to create cluster RBAC and a Docker engine matching the node architecture. Install Python 3.9+, Docker and kubectl. Create public Docker Hub repositories named bookstore-backend and bookstore-frontend. In PowerShell from the project root run

~~~powershell
kubectl config current-context
docker login
$owner = "rax909"
python deploy.py $owner v1 --publish
kubectl -n bookstore get pods,svc,pvc
~~~

The script pushes both images and prints their registry links. Record those URLs and the tag here after deployment. Use a fresh tag for changes. Omit --publish to reuse existing images. Run the script instead of applying the template directory directly. It generates two random passwords on first use, preserves the existing Secret, substitutes image names and loads the Prometheus and Grafana files into ConfigMaps. After editing monitoring files, rerun the script and restart the monitoring deployments.

Check five ready pods, frontend NodePort, internal ClusterIP services and a Bound books claim. Nginx forwards /api and /metrics to backend:3000. The API connects to postgres:5432 using DATABASE_URL. The PVC persists books. Orders are demo acknowledgments.

Run each forward in a separate terminal.

~~~powershell
kubectl -n bookstore port-forward svc/frontend 8080:80
kubectl -n bookstore port-forward svc/prometheus 9090:9090
kubectl -n bookstore port-forward svc/grafana 3001:3000
~~~

Open http://localhost:8080 and place a demo order. Capture the catalogue and confirmation. Check HTTP responses in another terminal.

~~~powershell
$base = 'http://localhost:8080'
$books = Invoke-RestMethod "$base/api/books"
$books
$body = @{bookIds=@($books[0].id)} | ConvertTo-Json
Invoke-WebRequest "$base/api/orders" -Method Post -ContentType application/json -Body $body -UseBasicParsing
(Invoke-WebRequest "$base/metrics" -UseBasicParsing).Content
~~~

Expect HTTP 201 with an order ID and counters for 200 and 201.

## Q2 | Monitoring

Check http://localhost:9090/targets for backend and cadvisor UP. The kubelet must authorize nodes/metrics and present a certificate trusted by the cluster CA for the discovered address. If the node target fails, check its TLS error and configure the correct kubelet CA and address before collecting CPU evidence. Wait five minutes with traffic, then run each expression at http://localhost:9090/query and capture the result.

~~~promql
sum(rate(http_requests_total[5m]))
~~~

Average requests per second over five minutes, including probes and scrapes.

~~~promql
sum by (status_code) (http_requests_total)
~~~

Cumulative requests by HTTP response code since process start.

~~~promql
sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))
~~~

CPU seconds per second across named workload containers, measured in cores. An empty result needs investigation.

Sign in as admin at http://localhost:3001 using the following locally decoded password. Keep it out of evidence.

~~~powershell
[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String((kubectl -n bookstore get secret credentials -o jsonpath='{.data.GRAFANA_PASSWORD}')))
~~~

Open [Online Bookstore Monitoring](http://localhost:3001/d/bookstore/online-bookstore-monitoring). The [dashboard JSON](grafana/dashboard.json) uses backend process CPU and scrape availability. The latter measures endpoint reachability. This setup does not install kube-state-metrics. Capture all four panels.

### Controlled alert demonstration

Use only in an isolated lab. The [rule](grafana/alert.yaml) evaluates every 30 seconds and requires more than 5% API errors for two minutes with at least 20 API calls in the rolling five-minute window. Probes and scrapes are excluded. Run with the frontend forward active.

~~~powershell
kubectl -n bookstore set env deployment/backend ALERT_TEST=true
try {
  kubectl -n bookstore rollout status deployment/backend
  1..240 | ForEach-Object {
    curl.exe -s -o NUL -w "%{http_code} " http://localhost:8080/api/test-error
    Start-Sleep 1
  }
} finally {
  kubectl -n bookstore set env deployment/backend ALERT_TEST-
  kubectl -n bookstore rollout status deployment/backend
}
~~~

Expect 503 responses. Watch http://localhost:3001/alerting/list and capture Pending and Firing. Confirm recovery after the window clears. If a forward drops, restart it.

## Submission checklist

Save cluster output, catalogue, order, metrics, target status, three query results, dashboard and alert screenshots in evidence/. Update this file with actual deployment and registry URLs. Commit and push to your fork. Open a PR to the instructor main branch with your name, university roll number, deployment details, application URL and summary of both tasks. Identify localhost links as local forwards. Submit the fork URL, mandatory PR URL, source, configuration, README and evidence on Moodle.

