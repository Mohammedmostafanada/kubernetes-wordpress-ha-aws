# WordPress High Availability Deployment on Kubernetes

This project deploys WordPress and MySQL fully inside Kubernetes with persistent storage, health checks, and high availability concepts.

## Architecture Overview

- WordPress runs as a Kubernetes Deployment.
- MySQL runs as a Kubernetes StatefulSet.
- WordPress uses shared EFS storage.
- MySQL uses EBS persistent storage.
- Liveness, readiness, and startup probes are added.
- HPA and PDB are used to improve availability.
- MySQL backup strategy is included using CronJob.

## Project Status

Work in progress.

## Repository Structure

```text
manifests/     Kubernetes YAML manifests
docs/          Step-by-step documentation
screenshots/   Execution screenshots
