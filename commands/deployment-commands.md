# Kubernetes EKS Deployment Commands

This document contains the major commands used during the end-to-end deployment of the 2048 Game application on Amazon Elastic Kubernetes Service (EKS).

## 1. Verify Prerequisites

Check the installation and versions of the required tools.

```bash
docker --version
kubectl version --client
eksctl version
aws --version
helm version
```

## 2. Configure AWS CLI

Configure AWS credentials and default settings.

```bash
aws configure
```

Verify AWS identity:

```bash
aws sts get-caller-identity
```

## 3. Create Amazon EKS Cluster

Create an EKS cluster named `demo-cluster` in the `us-east-1` region.

```bash
eksctl create cluster --name demo-cluster --region us-east-1
```

Update the local kubeconfig file:

```bash
aws eks update-kubeconfig --name demo-cluster --region us-east-1
```

Verify the cluster connection:

```bash
kubectl get nodes
```

## 4. Create AWS Fargate Profile

Create a Fargate profile for the `game-2048` namespace.

```bash
eksctl create fargateprofile \
    --cluster demo-cluster \
    --region us-east-1 \
    --name alb-sample-app \
    --namespace game-2048
```

## 5. Deploy the 2048 Application

Apply the Kubernetes YAML manifest:

```bash
kubectl apply -f 2048_full.yaml
```

Check the Kubernetes resources:

```bash
kubectl get pods -n game-2048
kubectl get svc -n game-2048
kubectl get ingress -n game-2048
```

## 6. Configure IAM OIDC Provider

Associate the IAM OIDC provider with the EKS cluster.

```bash
eksctl utils associate-iam-oidc-provider \
    --cluster demo-cluster \
    --region us-east-1 \
    --approve
```

## 7. Configure Helm Repository

Add the official AWS EKS Helm repository:

```bash
helm
