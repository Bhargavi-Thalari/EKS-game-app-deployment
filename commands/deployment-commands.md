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
helm repo add eks https://aws.github.io/eks-charts
```

Update Helm repositories:

```bash
helm repo update
```

Verify the configured repositories:

```bash
helm repo list
```

## 8. Verify AWS Load Balancer Controller

Check the deployments in the `kube-system` namespace:

```bash
kubectl get deployment -n kube-system
```

Check the AWS Load Balancer Controller pods:

```bash
kubectl get pods -n kube-system
```

Verify Kubernetes Ingress:

```bash
kubectl get ingress -n game-2048
```

## 9. Verify Application Deployment

Check all resources in the application namespace:

```bash
kubectl get all -n game-2048
```

Check the Ingress address:

```bash
kubectl get ingress -n game-2048
```

Once the Application Load Balancer DNS address is generated, open it in a web browser to access the deployed 2048 Game application.

---

## Important Notes

- Ensure AWS CLI is configured with valid credentials and appropriate permissions.
- The EKS cluster must be active before deploying Kubernetes resources.
- Configure the IAM policy and Kubernetes service account required by the AWS Load Balancer Controller.
- Install the AWS Load Balancer Controller using Helm with the appropriate cluster name, region, VPC ID, and service account configuration.
- Verify that the Fargate profile selectors match the Kubernetes namespace and pod labels.
- The Application Load Balancer DNS address may take a few minutes to become available.

**Project:** Kubernetes End-to-End Deployment on AWS EKS – 2048 Game

**AWS Region:** `us-east-1`

**Domain:** Cloud Computing and DevOps
