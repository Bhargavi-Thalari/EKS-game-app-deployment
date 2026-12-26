# Kubernetes End-to-End Deployment on AWS EKS – 2048 Game

## Project Overview

This project demonstrates the end-to-end deployment of the **2048 web application** on **Amazon Elastic Kubernetes Service (EKS)**.

The application is deployed using Kubernetes manifests and exposed publicly through an **AWS Application Load Balancer (ALB)** using the AWS Load Balancer Controller.

## Technologies Used

- Amazon Web Services (AWS)
- Amazon Elastic Kubernetes Service (EKS)
- AWS Fargate
- Kubernetes
- Docker
- kubectl
- eksctl
- AWS CLI
- Helm
- IAM and OIDC
- AWS Application Load Balancer (ALB)

## Architecture and Workflow

1. Installed and configured the required DevOps tools.
2. Created an Amazon EKS cluster.
3. Configured kubectl to connect to the EKS cluster.
4. Created an AWS Fargate profile.
5. Deployed the 2048 application using Kubernetes YAML manifests.
6. Configured the IAM OIDC provider and IAM policies.
7. Installed Helm and configured the EKS Helm repository.
8. Installed the AWS Load Balancer Controller.
9. Configured Kubernetes Ingress resources.
10. Exposed the application using an AWS Application Load Balancer.
11. Verified the deployment and accessed the 2048 game through the ALB DNS endpoint.

## Project Configuration

| Configuration | Value |
|---|---|
| EKS Cluster Name | `demo-cluster` |
| AWS Region | `us-east-1` |
| Fargate Profile | `alb-sample-app` |
| Kubernetes Namespace | `game-2048` |
| Application | 2048 Game |
| Load Balancer | Application Load Balancer |

## Project Structure

```text
eks-2048-game-deployment/
│
├── README.md
│
├── prerequisites/
│
├── commands/
│
├── kubernetes/
│   └── 2048_full.yaml
│
└── screenshots/
    ├── 01-prerequisites.png
    ├── 02-cluster-creation.png
    ├── 03-iam-configuration.png
    ├── 04-2048-game.png
    ├── 05-helm-alb-verification.png
    ├── 06_Plicies_creation.png
    └── 07-deployment-verification.png
```

## Implementation Screenshots

### 1. Prerequisites and Tool Verification

Verified the installation of the required DevOps tools, including Docker, Minikube, kubectl, eksctl, and AWS CLI.

![Prerequisites](screenshots/01-prerequisites.png)

### 2. Amazon EKS Cluster Creation

Successfully created the EKS cluster named `demo-cluster` in the `us-east-1` AWS region.

![Cluster Creation](screenshots/02-cluster-creation.png)

### 3. IAM and OIDC Configuration

Configured IAM OIDC integration to enable secure AWS permissions for the AWS Load Balancer Controller.

![IAM Configuration](screenshots/03-iam-configuration.png)

### 4. 2048 Application Deployment

Deployed the 2048 game application using Kubernetes manifests and verified that the application was accessible.

![2048 Game](screenshots/04-2048-game.png)

### 5. Helm and AWS Load Balancer Controller Verification

Installed Helm and verified the successful deployment of the AWS Load Balancer Controller.

![Helm and ALB Verification](screenshots/05-helm-alb-verification.png)

### 6. IAM Policy Creation

Created the required IAM policy to provide permissions for the AWS Load Balancer Controller.

![IAM Policy Creation](screenshots/06_Plicies_creation.png)

### 7. Kubernetes Deployment Verification

Verified the AWS Load Balancer Controller deployment and Kubernetes Ingress resources.

![Deployment Verification](screenshots/07-deployment-verification.png)

## Learning Outcomes

- Gained practical experience with Amazon EKS and Kubernetes architecture.
- Learned to deploy applications using Kubernetes manifests.
- Understood AWS Fargate profiles and their configuration.
- Worked with IAM roles, policies, and OIDC integration.
- Learned to install Kubernetes components using Helm.
- Configured the AWS Load Balancer Controller.
- Understood Kubernetes Ingress and external application access.
- Gained hands-on experience deploying containerized applications on AWS.

## References

- **Learning Repository:** [AWS DevOps Zero to Hero – Day 22](https://github.com/iam-veeramalla/aws-devops-zero-to-hero/tree/main/day-22)
- **Tutorial:** Kubernetes End-to-End Implementation on EKS by Abhishek Veeramalla.
- **Official Documentation:** [Amazon EKS Documentation](https://docs.aws.amazon.com/eks/)

---

**Project Domain:** Cloud Computing and DevOps

**Cloud Platform:** Amazon Web Services (AWS)

