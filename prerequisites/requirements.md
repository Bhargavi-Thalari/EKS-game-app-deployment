# Prerequisites

The following tools, services, and configurations are required for the Kubernetes 2048 Game deployment on Amazon Elastic Kubernetes Service (EKS).

## 1. AWS Account

- An active AWS account.
- Appropriate IAM permissions to create and manage EKS, IAM, EC2, and Elastic Load Balancing resources.
- AWS Region: `us-east-1` (N. Virginia).

## 2. Required Tools

| Tool | Purpose |
|---|---|
| Docker | Container management |
| AWS CLI | Interacting with AWS services |
| kubectl | Managing Kubernetes resources |
| eksctl | Creating and managing EKS clusters |
| Helm | Installing Kubernetes applications and controllers |
| Git | Version control |

## 3. Kubernetes and AWS Configuration

The following AWS and Kubernetes components are required:

- Amazon EKS cluster.
- AWS Fargate profile.
- IAM OIDC provider.
- IAM policy for AWS Load Balancer Controller.
- Kubernetes service account with appropriate IAM permissions.
- AWS Application Load Balancer (ALB).

## 4. Application Requirements

- 2048 Game Kubernetes YAML manifest.
- Kubernetes Deployment.
- Kubernetes Service.
- Kubernetes Ingress.

## 5. Reference

- [Amazon EKS Official Documentation](https://docs.aws.amazon.com/eks/)
- [AWS CLI Documentation](https://docs.aws.amazon.com/cli/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Helm Documentation](https://helm.sh/docs/)

---

**Project:** Kubernetes End-to-End Deployment on AWS EKS – 2048 Game

**Domain:** Cloud Computing and DevOps
