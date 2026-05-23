# Kubernetes DevOps Platform on RHEL 9

## Overview

Built a Kubernetes-based DevOps platform on RHEL 9 using kubeadm, containerd, Docker, Jenkins, and GitHub.

This project demonstrates containerized application deployment, Kubernetes orchestration, CI/CD basics, and Linux server administration.

---

## Infrastructure

| Node | Purpose |
|------|----------|
| devops-control | Jenkins, Docker, Git |
| k8s-master | Kubernetes control plane |
| k8s-worker | Runs application workloads |

---

## Technologies Used

- RHEL 9
- Kubernetes
- Docker
- Jenkins
- GitHub
- Flask
- containerd
- Calico CNI

---

## Features Implemented

- Configured Kubernetes cluster using kubeadm
- Added worker node to cluster
- Installed Calico networking
- Deployed Flask application on Kubernetes
- Containerized application using Docker
- Pushed Docker image to Docker Hub
- Exposed application using NodePort
- Installed Jenkins for CI/CD

---

## Deployment Workflow

```text
GitHub
   ↓
Docker Build
   ↓
Docker Hub
   ↓
Kubernetes Deployment
   ↓
Application exposed via NodePort

## Docker Hub Repository

https://hub.docker.com/r/08121999/flask-app
