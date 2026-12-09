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

## Report the containers

- List the images with their base, their size, and their secrets handling.
- List the Compose services and the Kubernetes objects.
- List the probes, the resources, and the scaling rules.
- End with a verdict, meaning the app ships the same everywhere, or the list of gaps.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
