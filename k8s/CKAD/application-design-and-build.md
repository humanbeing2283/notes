# Domain 1: Application Design and Build (20%)

## Topics Covered
- Define, build and modify container images
- Choose and use the right workload resource
- Understand multi-container Pod design patterns
- Utilize persistent and ephemeral volumes

---

## 1.1 Container Images

### Dockerfile Basics

A container image is built from a `Dockerfile` — a set of instructions that define the application environment.

```dockerfile
# Multi-stage build (recommended for CKAD)
FROM golang:1.21 AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o myapp .

FROM alpine:3.19
RUN adduser -D appuser
USER appuser
COPY --from=builder /app/myapp /usr/local/bin/myapp
EXPOSE 8080
ENTRYPOINT ["myapp"]
```

### Key Dockerfile Instructions

| Instruction    | Purpose                                          | Example                              |
|---------------|--------------------------------------------------|--------------------------------------|
| `FROM`        | Base image                                       | `FROM python:3.12-slim`             |
| `WORKDIR`     | Set working directory                            | `WORKDIR /app`                      |
| `COPY`        | Copy files from host to image                    | `COPY . .`                          |
| `RUN`         | Execute command during build                     | `RUN pip install -r requirements.txt`|
| `EXPOSE`      | Document which port the app listens on           | `EXPOSE 8080`                       |
| `ENV`         | Set environment variable                         | `ENV APP_ENV=production`            |
| `CMD`         | Default command (can be overridden)              | `CMD ["python", "app.py"]`         |
| `ENTRYPOINT`  | Fixed command (args appended)                    | `ENTRYPOINT ["./start.sh"]`        |
| `USER`        | Run as non-root user                             | `USER 1000`                         |
| `ARG`         | Build-time variable                              | `ARG VERSION=1.0`                   |

### CMD vs ENTRYPOINT

```dockerfile
# CMD — can be fully overridden at runtime
CMD ["nginx", "-g", "daemon off;"]
# docker run myimage echo hello   → runs "echo hello" instead

# ENTRYPOINT — fixed command, runtime args are appended
ENTRYPOINT ["nginx"]
CMD ["-g", "daemon off;"]
# docker run myimage -c /etc/nginx/custom.conf   → runs "nginx -c /etc/nginx/custom.conf"
```

In Kubernetes Pod spec:
- `command` overrides `ENTRYPOINT`
- `args` overrides `CMD`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
  containers:
  - name: myapp
    image: myimage:1.0
    command: ["/bin/sh"]         # overrides ENTRYPOINT
    args: ["-c", "echo hello"]  # overrides CMD
```

### Building and Pushing Images

```bash
# Build image
docker build -t myregistry/myapp:v1 .

# Tag image
docker tag myapp:latest myregistry/myapp:v1

# Push to registry
docker push myregistry/myapp:v1

# Build with build args
docker build --build-arg VERSION=2.0 -t myapp:v2 .
```

### Image Security Best Practices
- Use **minimal base images** (alpine, distroless, scratch)
- Run as **non-root user**
- Use **multi-stage builds** to minimize final image size
- Pin **specific image tags** (not `latest`)
- Scan images for vulnerabilities

---

## 1.2 Workload Resources

### Pod — The Smallest Deployable Unit

A Pod is one or more containers that share network and storage.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
    tier: frontend
spec:
  containers:
  - name: nginx
    image: nginx:1.25
    ports:
    - containerPort: 80
    resources:
      requests:
        cpu: "100m"
        memory: "128Mi"
      limits:
        cpu: "250m"
        memory: "256Mi"
```

```bash
# Imperative — fastest way
kubectl run nginx --image=nginx:1.25 --port=80

# Generate YAML without creating
kubectl run nginx --image=nginx:1.25 --dry-run=client -o yaml > pod.yaml
```

### Deployment — Declarative Updates for Pods

Manages ReplicaSets, supports rolling updates and rollbacks.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: webapp
  labels:
    app: webapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: nginx:1.25
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "500m"
            memory: "256Mi"
```

```bash
# Create deployment
kubectl create deployment webapp --image=nginx:1.25 --replicas=3

# Scale
kubectl scale deployment webapp --replicas=5

# Update image
kubectl set image deployment/webapp webapp=nginx:1.26

# Check rollout status
kubectl rollout status deployment/webapp

# View history
kubectl rollout history deployment/webapp

# Rollback
kubectl rollout undo deployment/webapp
kubectl rollout undo deployment/webapp --to-revision=2
```

### ReplicaSet

Usually managed by Deployments, but understand the spec:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: webapp-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: webapp
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
      - name: webapp
        image: nginx:1.25
```

### DaemonSet — One Pod Per Node

Runs a copy of a Pod on every (or selected) node. Used for log collectors, monitoring agents, network plugins.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: log-collector
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: log-collector
  template:
    metadata:
      labels:
        app: log-collector
    spec:
      containers:
      - name: fluentd
        image: fluentd:v1.16
        volumeMounts:
        - name: varlog
          mountPath: /var/log
      volumes:
      - name: varlog
        hostPath:
          path: /var/log
```

### Job — Run to Completion

Runs a Pod until it completes successfully.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: pi-calculator
spec:
  completions: 5       # total successful completions needed
  parallelism: 2       # run 2 pods at a time
  backoffLimit: 4       # retries before marking failed
  activeDeadlineSeconds: 120  # max duration
  template:
    spec:
      containers:
      - name: pi
        image: perl:5.38
        command: ["perl", "-Mbignum=bpi", "-wle", "print bpi(2000)"]
      restartPolicy: Never   # or OnFailure
```

```bash
# Create job imperatively
kubectl create job pi-calc --image=perl:5.38 -- perl -Mbignum=bpi -wle "print bpi(100)"

# Check job status
kubectl get jobs
kubectl describe job pi-calc
kubectl logs job/pi-calc
```

### CronJob — Scheduled Jobs

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-report
spec:
  schedule: "0 2 * * *"           # 2 AM daily
  concurrencyPolicy: Forbid        # Allow | Forbid | Replace
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  startingDeadlineSeconds: 200
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: report
            image: busybox:1.36
            command: ["/bin/sh", "-c", "echo Running daily report at $(date)"]
          restartPolicy: OnFailure
```

```bash
# Create cronjob imperatively
kubectl create cronjob daily-report --image=busybox:1.36 --schedule="0 2 * * *" \
  -- /bin/sh -c "echo Running daily report"
```

### Cron Schedule Format

```
┌───────────── minute (0–59)
│ ┌───────────── hour (0–23)
│ │ ┌───────────── day of month (1–31)
│ │ │ ┌───────────── month (1–12)
│ │ │ │ ┌───────────── day of week (0–6, Sun=0)
│ │ │ │ │
* * * * *
```

| Expression      | Meaning               |
|----------------|-----------------------|
| `*/5 * * * *`  | Every 5 minutes       |
| `0 * * * *`    | Every hour            |
| `0 0 * * *`    | Midnight daily        |
| `0 2 * * 1`    | 2 AM every Monday     |
| `0 0 1 * *`    | Midnight, 1st of month|

### Workload Resource Decision Guide

```
Need exactly one pod?                  → Pod
Need multiple replicas with updates?   → Deployment
Need one pod per node?                 → DaemonSet
Need to run a task to completion?      → Job
Need to run a task on a schedule?      → CronJob
Need stable network identity + storage?→ StatefulSet
```

---

## 1.3 Multi-Container Pod Patterns

Containers in the same Pod share:
- **Network namespace** — same IP, can use `localhost`
- **Storage volumes** — shared `emptyDir` or other volumes
- **Lifecycle** — scheduled together on the same node

### Init Containers

Run **before** the main containers start. Must complete successfully.

Use cases: wait for a service, pre-populate data, run migrations.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webapp
spec:
  initContainers:
  - name: wait-for-db
    image: busybox:1.36
    command: ['sh', '-c', 'until nslookup mysql-service; do echo waiting for db; sleep 2; done']
  - name: init-schema
    image: mysql:8.0
    command: ['sh', '-c', 'mysql -h mysql-service -u root -p$MYSQL_ROOT_PASSWORD < /schema/init.sql']
    envFrom:
    - secretRef:
        name: db-credentials
    volumeMounts:
    - name: schema
      mountPath: /schema
  containers:
  - name: webapp
    image: myapp:v1
    ports:
    - containerPort: 8080
  volumes:
  - name: schema
    configMap:
      name: db-schema
```

### Sidecar Pattern

A helper container that **runs alongside** the main container for the entire Pod lifecycle.

Use cases: log shipping, proxy, file sync, TLS termination.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-logging
spec:
  containers:
  - name: app
    image: myapp:v1
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
  - name: log-shipper
    image: fluentd:v1.16
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
      readOnly: true
  volumes:
  - name: logs
    emptyDir: {}
```

### Ambassador Pattern

A proxy container that abstracts external service access.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-ambassador
spec:
  containers:
  - name: app
    image: myapp:v1
    env:
    - name: DB_HOST
      value: "localhost"       # talks to ambassador on localhost
    - name: DB_PORT
      value: "5432"
  - name: ambassador
    image: haproxy:2.9
    ports:
    - containerPort: 5432
    volumeMounts:
    - name: config
      mountPath: /usr/local/etc/haproxy
  volumes:
  - name: config
    configMap:
      name: haproxy-config
```

### Adapter Pattern

Transforms output from the main container into a standardized format.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-adapter
spec:
  containers:
  - name: app
    image: myapp:v1
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
  - name: log-adapter
    image: my-log-transformer:v1
    command: ["/bin/sh", "-c"]
    args:
    - |
      tail -F /var/log/app/output.log | \
      while read line; do
        echo "{\"timestamp\":\"$(date -u +%Y-%m-%dT%H:%M:%SZ)\",\"msg\":\"$line\"}" >> /var/log/app/formatted.log
      done
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
  volumes:
  - name: logs
    emptyDir: {}
```

---

## 1.4 Persistent and Ephemeral Volumes

### Volume Types Overview

| Type           | Lifetime        | Use Case                            |
|---------------|-----------------|-------------------------------------|
| `emptyDir`    | Pod lifetime    | Scratch space, sharing between containers |
| `hostPath`    | Node lifetime   | Access node filesystem (testing only)|
| `configMap`   | As long as CM   | Mount config files                  |
| `secret`      | As long as Secret| Mount sensitive data               |
| `PVC`         | Until deleted   | Persistent storage                  |

### emptyDir — Ephemeral Shared Storage

Created when Pod is assigned to a node, deleted when Pod is removed.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-volume-pod
spec:
  containers:
  - name: writer
    image: busybox:1.36
    command: ["/bin/sh", "-c"]
    args:
    - while true; do
        echo "$(date) — Hello from writer" >> /data/output.txt;
        sleep 5;
      done
    volumeMounts:
    - name: shared-data
      mountPath: /data
  - name: reader
    image: busybox:1.36
    command: ["/bin/sh", "-c", "tail -f /data/output.txt"]
    volumeMounts:
    - name: shared-data
      mountPath: /data
  volumes:
  - name: shared-data
    emptyDir: {}
```

### PersistentVolume (PV) and PersistentVolumeClaim (PVC)

**PV** — cluster-level storage resource (provisioned by admin or dynamically)  
**PVC** — namespace-level request for storage (used by Pods)

```yaml
# PersistentVolume (admin creates this)
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-data
spec:
  capacity:
    storage: 5Gi
  accessModes:
  - ReadWriteOnce          # RWO, ROX, RWX
  persistentVolumeReclaimPolicy: Retain   # Retain, Delete, Recycle
  storageClassName: standard
  hostPath:
    path: /mnt/data
---
# PersistentVolumeClaim (developer creates this)
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data-pvc
  namespace: default
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 3Gi
  storageClassName: standard
---
# Pod using the PVC
apiVersion: v1
kind: Pod
metadata:
  name: app-with-storage
spec:
  containers:
  - name: app
    image: nginx:1.25
    volumeMounts:
    - name: data
      mountPath: /usr/share/nginx/html
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: app-data-pvc
```

### Access Modes

| Mode              | Short | Description                        |
|-------------------|-------|------------------------------------|
| ReadWriteOnce     | RWO   | Read-write by a single node        |
| ReadOnlyMany      | ROX   | Read-only by many nodes            |
| ReadWriteMany     | RWX   | Read-write by many nodes           |
| ReadWriteOncePod  | RWOP  | Read-write by a single Pod (1.27+) |

### Reclaim Policies

| Policy   | Behavior                                          |
|----------|---------------------------------------------------|
| Retain   | PV data preserved after PVC deleted (manual cleanup)|
| Delete   | PV and underlying storage deleted with PVC        |
| Recycle  | Basic scrub (`rm -rf /thevolume/*`), deprecated   |

### StorageClass — Dynamic Provisioning

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/gce-pd
parameters:
  type: pd-ssd
reclaimPolicy: Delete
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer
```

When a PVC references this StorageClass, a PV is **automatically created**.

---

## 1.5 Exercises — Application Design and Build

### Exercise 1: Container Command Override
Create a Pod named `cmd-pod` using image `busybox:1.36` that:
- Overrides the entrypoint to `/bin/sh`
- Runs the command: `echo "CKAD is fun" && sleep 3600`

<details>
<summary>Solution</summary>

```bash
kubectl run cmd-pod --image=busybox:1.36 --command -- /bin/sh -c "echo 'CKAD is fun' && sleep 3600"
```

Or via YAML:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: cmd-pod
spec:
  containers:
  - name: cmd-pod
    image: busybox:1.36
    command: ["/bin/sh", "-c"]
    args: ["echo 'CKAD is fun' && sleep 3600"]
```
</details>

### Exercise 2: Create a Job
Create a Job named `count-job` that:
- Uses image `busybox:1.36`
- Counts from 1 to 10 (`seq 1 10`)
- Needs 3 successful completions
- Runs 2 pods in parallel
- Has a backoff limit of 2

<details>
<summary>Solution</summary>

```bash
kubectl create job count-job --image=busybox:1.36 --dry-run=client -o yaml -- /bin/sh -c "seq 1 10" > job.yaml
```

Edit `job.yaml`:
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: count-job
spec:
  completions: 3
  parallelism: 2
  backoffLimit: 2
  template:
    spec:
      containers:
      - name: count-job
        image: busybox:1.36
        command: ["/bin/sh", "-c", "seq 1 10"]
      restartPolicy: Never
```

```bash
kubectl apply -f job.yaml
kubectl get jobs -w
kubectl logs job/count-job
```
</details>

### Exercise 3: CronJob
Create a CronJob named `log-time` that:
- Runs every 2 minutes
- Uses image `busybox:1.36`
- Prints the current date and time
- Keeps 2 successful and 1 failed job history

<details>
<summary>Solution</summary>

```bash
kubectl create cronjob log-time --image=busybox:1.36 --schedule="*/2 * * * *" \
  -- /bin/sh -c "echo Current time: $(date)"
```

Full YAML:
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: log-time
spec:
  schedule: "*/2 * * * *"
  successfulJobsHistoryLimit: 2
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: log-time
            image: busybox:1.36
            command: ["/bin/sh", "-c", "echo Current time: $(date)"]
          restartPolicy: OnFailure
```
</details>

### Exercise 4: Multi-Container Pod with Init Container
Create a Pod named `web-init` with:
- An init container named `init-page` using `busybox:1.36` that writes "Hello from init" to `/work-dir/index.html`
- A main container named `nginx` using `nginx:1.25` that serves files from `/usr/share/nginx/html`
- Both containers share an `emptyDir` volume

<details>
<summary>Solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-init
spec:
  initContainers:
  - name: init-page
    image: busybox:1.36
    command: ["/bin/sh", "-c", "echo 'Hello from init' > /work-dir/index.html"]
    volumeMounts:
    - name: workdir
      mountPath: /work-dir
  containers:
  - name: nginx
    image: nginx:1.25
    ports:
    - containerPort: 80
    volumeMounts:
    - name: workdir
      mountPath: /usr/share/nginx/html
  volumes:
  - name: workdir
    emptyDir: {}
```

Verify:
```bash
kubectl apply -f web-init.yaml
kubectl exec web-init -- curl -s localhost
# Output: Hello from init
```
</details>

### Exercise 5: Sidecar Container
Create a Pod named `sidecar-pod` with:
- A main container named `app` using `busybox:1.36` that writes a timestamp to `/var/log/app.log` every 3 seconds
- A sidecar container named `logger` using `busybox:1.36` that tails `/var/log/app.log`
- Shared `emptyDir` volume mounted at `/var/log`

<details>
<summary>Solution</summary>

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-pod
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["/bin/sh", "-c"]
    args:
    - while true; do
        echo "$(date) - App running" >> /var/log/app.log;
        sleep 3;
      done
    volumeMounts:
    - name: logs
      mountPath: /var/log
  - name: logger
    image: busybox:1.36
    command: ["/bin/sh", "-c", "tail -f /var/log/app.log"]
    volumeMounts:
    - name: logs
      mountPath: /var/log
  volumes:
  - name: logs
    emptyDir: {}
```

Verify:
```bash
kubectl apply -f sidecar-pod.yaml
kubectl logs sidecar-pod -c logger -f
```
</details>

### Exercise 6: PV and PVC
1. Create a PersistentVolume named `task-pv` with 1Gi storage, `ReadWriteOnce`, hostPath `/mnt/task-data`, storageClassName `manual`
2. Create a PersistentVolumeClaim named `task-pvc` requesting 500Mi from storageClass `manual`
3. Create a Pod named `task-pod` using `nginx:1.25` that mounts the PVC at `/usr/share/nginx/html`

<details>
<summary>Solution</summary>

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: task-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadWriteOnce
  storageClassName: manual
  hostPath:
    path: /mnt/task-data
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: task-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 500Mi
  storageClassName: manual
---
apiVersion: v1
kind: Pod
metadata:
  name: task-pod
spec:
  containers:
  - name: nginx
    image: nginx:1.25
    volumeMounts:
    - name: task-vol
      mountPath: /usr/share/nginx/html
  volumes:
  - name: task-vol
    persistentVolumeClaim:
      claimName: task-pvc
```

Verify:
```bash
kubectl apply -f pv-pvc.yaml
kubectl get pv,pvc
# PVC should show "Bound" status
kubectl describe pod task-pod | grep -A5 Volumes
```
</details>
