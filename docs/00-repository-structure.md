# 00 - Repository Structure

## Purpose

Before deploying any Kubernetes resources, the project repository was organized to keep Kubernetes manifests, documentation, and screenshots separated and easy to maintain.

This makes the project easier to understand, review, troubleshoot, and present on GitHub.

## Repository Layout

~~~text
wordpress-k8s-ha/
├── README.md
├── .gitignore
├── .gitattributes
├── manifests/
│   ├── namespace.yaml
│   ├── storage/
│   ├── mysql/
│   ├── wordpress/
│   └── ops/
├── docs/
└── screenshots/
~~~

## Directory Explanation

### manifests/

Contains all Kubernetes YAML manifests used to deploy the project.

### manifests/storage/

Contains storage-related Kubernetes resources such as StorageClass, PersistentVolume, and PersistentVolumeClaim.

### manifests/mysql/

Contains all MySQL-related Kubernetes resources such as Secret, Service, Headless Service, and StatefulSet.

MySQL is deployed using a StatefulSet because it needs stable identity and persistent storage.

### manifests/wordpress/

Contains all WordPress-related Kubernetes resources such as Secret, Deployment, and Service.

WordPress is deployed using a Deployment because the application layer can run multiple replicas.

### manifests/ops/

Contains operational resources used to improve availability and reliability such as HPA, PDB, and backup CronJob.

### docs/

Contains step-by-step documentation for each project phase.

### screenshots/

Contains selected screenshots used as proof of implementation.

Screenshots are not taken for every command. Only important verification points are captured to keep the documentation clean and readable.

## Screenshot

![Repository Structure](../screenshots/00-repo-structure.png)

## Notes

The repository is structured this way to make the project easier to maintain and easier for others to understand when reviewing it on GitHub.
