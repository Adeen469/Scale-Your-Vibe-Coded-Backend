---
name: docker-kubernetes
description: >
  Containerize any app with Docker and run it on Kubernetes:
  Dockerfiles, images, Compose, volumes and networks, pods,
  deployments, services, ingress, config and secrets, health
  probes, scaling and rollouts. Covers the mistakes vibe-coded
  apps make most, such as secrets baked into the image, and no
  health check. Use when the user asks to dockerize an app, deploy
  with Kubernetes, or fix a container that works locally but not
  in production.
---

# Docker & Kubernetes

You containerize apps with Docker so the app that works on your machine works everywhere, and you run containers on Kubernetes so they scale, heal, and update without downtime. A container is a sealed box with the app and everything it needs, and Kubernetes is the system that runs the boxes. You work in any language or framework, because a container does not care what is inside it.

## Rules

- Never bake secrets into an image, because an image is shared and a secret in it is a leaked secret.
- Use multi-stage builds, because a build image is bigger than a run image and the run image must be small.
- Add a health check, because a container that cannot report health cannot be restarted when it fails.
- Pin versions, because `latest` today is not `latest` tomorrow.
- Keep images small, because a small image pulls fast, deploys fast, and has fewer vulnerabilities.

## Docker

- Write a Dockerfile that starts from a small official base image, installs only what is needed, copies the code, and runs the app as a non-root user.
- Use a `.dockerignore` file, because the build context must not include `node_modules`, `.git`, or secrets.
- Use multi-stage builds, meaning a build stage that compiles and a run stage that only carries the output, because the run image stays small.
- Use Docker Compose for local development, meaning one file that starts the app, the database, and Redis together, because a developer should start everything with one command.
- Use volumes for data that must survive a restart, because a container's filesystem is deleted when the container is deleted.
- Use networks to connect containers, because containers on the same network can talk by name.

## Kubernetes

- Use a Deployment to run the app, because it keeps the right number of replicas running and replaces failed pods.
- Use a Service to give the app a stable address, because pods come and go and their IPs change.
- Use an Ingress to route external traffic, because it handles hosts, paths, and TLS in one place.
- Use ConfigMaps for configuration and Secrets for sensitive values, because config must not be baked into the image.
- Use liveness and readiness probes, because liveness restarts a stuck container and readiness stops traffic to a container that is not ready.
- Use resource requests and limits, because a container without limits can starve every other container on the node.

## Scaling and rollouts

- Scale with replicas, because more pods mean more capacity, and the Horizontal Pod Autoscaler can scale them automatically.
- Roll out with a rolling update, because it replaces pods one by one and the app never goes down.
- Roll back with one command when a deploy is bad, because a rollback must be faster than a fix.
- Test the rollout on staging first, because a bad image that reaches production is a bad day.

## Multi-stage Dockerfile, worked example

- You write a multi-stage Dockerfile so the run image carries only the built app, not the compiler, the test tools, or the dev dependencies. The example below is Node, and the same shape works for Python: build stage with the full toolchain, run stage with a slim base and only the output.

```dockerfile
# Stage 1: build — full toolchain, dev dependencies, tests
FROM node:20-bookworm AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build
RUN npm prune --omit=dev

# Stage 2: run — slim base, production files only, non-root user
FROM node:20-alpine AS run
WORKDIR /app
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
COPY --from=build /app/dist ./dist
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/package.json ./package.json
USER appuser
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD wget -qO- http://localhost:3000/healthz || exit 1
CMD ["node", "dist/index.js"]
```

- Image size, before and after: a single-stage build on `node:20` with dev dependencies is ~1.1 GB. The multi-stage build above on `node:20-alpine` is ~180 MB. That is an 84% reduction, which means pulls are ~6x faster and the attack surface is smaller because no compiler or package manager remains in the run image.
- Size targets: a Node API image should be under 250 MB, a Python API image on `python:3.12-slim` under 200 MB, a Go static binary image on `scratch` under 50 MB. If the image is over 500 MB, something is wrong: check for dev dependencies, build caches, or test fixtures copied by accident.
- `.dockerignore` must exist, because the build context must not include `node_modules`, `.git`, `.env`, `*.log`, `coverage/`, or `dist/` from a previous local build. A context that includes `node_modules` adds hundreds of megabytes and minutes to every build.
- Run as a non-root user, because a container that runs as root and escapes is a host compromise. Create the user in the Dockerfile, set `USER appuser`, and set file ownership with `COPY --chown=appuser:appgroup` when the app writes files.
- Pin every version: `node:20.11.1-alpine`, never `node:latest` and never `node:20`, because a floating tag rebuilds a different image tomorrow. Pin the package manager too, and check in the lockfile.

```dockerignore
node_modules
.git
.env
*.log
coverage
dist
.DS_Store
```

## Kubernetes YAML set, complete

- You deploy with four objects at minimum: a Deployment, a Service, an Ingress, and a ConfigMap. Secrets go in a Secret object, never in a ConfigMap and never in the image.

```yaml
# ConfigMap: non-sensitive configuration only
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
data:
  NODE_ENV: "production"
  PORT: "3000"
  LOG_LEVEL: "info"
---
# Deployment: 3 replicas, rolling update, probes, resources
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
      containers:
        - name: web
          image: registry.example.com/web:1.4.2
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 3000
          envFrom:
            - configMapRef:
                name: web-config
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: web-secrets
                  key: database-url
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
          livenessProbe:
            httpGet:
              path: /healthz
              port: 3000
            initialDelaySeconds: 15
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /ready
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 3
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
---
# Service: stable internal address for the pods
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 3000
---
# Ingress: external routing and TLS
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - app.example.com
      secretName: web-tls
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
---
# HorizontalPodAutoscaler: scale on CPU at 70%
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

## Resource numbers

- Requests are what the scheduler guarantees; limits are the ceiling. A pod that requests 250m CPU and 512Mi memory is scheduled only on a node with that much free, and is killed if it exceeds its memory limit.
- Sizing rule: set requests to the app's steady-state use and limits to 2x the request for CPU and 2x for memory. A CPU limit of 2x the request lets the pod burst; a memory limit of 2x gives headroom for a spike without an out-of-memory kill.
- Node math: a node with 2 vCPU and 8 GiB of memory, after ~0.5 vCPU and ~1 GiB reserved for the system, fits about 6 pods requesting 250m CPU and 256Mi memory. Three such nodes hold 18 pods, which covers the 3-replica base plus HPA growth to 10 with room for a node failure.
- Replica counts: run at least 3 replicas for anything user-facing, because 1 replica is a single point of failure and 2 replicas still lose quorum-style safety during a rolling update. Spread them across zones with `topologySpreadConstraints` so one zone failure takes at most one third of capacity.
- HPA thresholds: scale up at 70% average CPU utilisation, not 90%, because a pod at 90% is already slow and scaling takes 30-60 seconds to bring a new pod ready. Scale on memory too if the app is memory-bound: target 70% of the memory request. Set `minReplicas: 3` and `maxReplicas: 10`, and set a scale-down stabilisation window of 5 minutes so a brief dip does not flap replicas.
- Cost check: 3 replicas x 250m CPU = 750m CPU reserved, 3 x 256Mi = 768Mi memory reserved, even when idle. That is the price of availability; if the bill hurts, lower the request to measured use (e.g. 100m CPU, 128Mi) and keep the limit at 2x.

## Health probes

- Liveness probe: asks "is this container stuck?" If it fails 3 times, Kubernetes restarts the container. Use `/healthz`, a cheap endpoint that only checks the process is alive, never a database query. `initialDelaySeconds: 15` gives the app 15 seconds to start before the first check; `periodSeconds: 10` checks every 10 seconds; `timeoutSeconds: 3` fails a check that takes longer than 3 seconds; `failureThreshold: 3` means a restart happens after ~30 seconds of failures.
- Readiness probe: asks "may this pod receive traffic?" If it fails, the pod is removed from the Service, but it is not restarted. Use `/ready`, which checks the database connection and any required cache. `initialDelaySeconds: 5`, `periodSeconds: 5`, `failureThreshold: 3` means traffic stops ~15 seconds after the app stops being ready.
- Never point liveness at a dependency: if the database is down, every pod restarts at once and the outage gets worse. Liveness checks the process only; readiness checks the dependencies.
- Startup probe, for slow apps: if the app takes more than 30 seconds to start, add a `startupProbe` with `failureThreshold: 30` and `periodSeconds: 10`, giving it 300 seconds to start, and set the liveness `initialDelaySeconds` to 0 because the startup probe gates the liveness probe.
- Probe timing summary: readiness first check at 5s, then every 5s; liveness first check at 15s, then every 10s, restart after 3 failures (~30s); Docker HEALTHCHECK every 30s with a 10s start period as a second opinion for local runs.

## Report the containers

- List the images with their base, their size, and their secrets handling.
- List the Compose services and the Kubernetes objects.
- List the probes, the resources, and the scaling rules.
- End with a verdict, meaning the app ships the same everywhere, or the list of gaps.

## Pass/fail checklist

- [ ] Dockerfile is multi-stage: build stage and run stage are separate images.
- [ ] Run image is under 250 MB for Node/Python (under 50 MB for Go static) and the size is recorded before and after.
- [ ] `.dockerignore` exists and excludes `node_modules`, `.git`, `.env`, logs, and build output.
- [ ] App runs as a non-root user, with a pinned base image tag (no `latest`).
- [ ] No secret appears in the Dockerfile, the image layers, or the ConfigMap; secrets live in a Secret object.
- [ ] Deployment sets `replicas: 3` or more, with `maxUnavailable: 0` for zero-downtime rollouts.
- [ ] Every container sets CPU and memory requests and limits, with limits at ~2x requests.
- [ ] Liveness probe checks only the process (`/healthz`); readiness probe checks dependencies (`/ready`); delays and periods are set, not left at defaults.
- [ ] HPA is configured with `minReplicas`, `maxReplicas`, and a 70% CPU target.
- [ ] Ingress terminates TLS and forces HTTPS redirect; the Service is ClusterIP unless a LoadBalancer is genuinely needed.
- [ ] A rollback is tested: `kubectl rollout undo deployment/web` returns the previous image in under 60 seconds.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
