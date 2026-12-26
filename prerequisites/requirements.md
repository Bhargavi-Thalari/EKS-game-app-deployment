\# Prerequisites



The following tools and services were used for the Kubernetes deployment on Amazon EKS.



\## 1. AWS Account



\- An active AWS account.

\- IAM permissions to create and manage EKS, IAM, EC2 and Elastic Load Balancing resources.

\- AWS region: `us-east-1` (N. Virginia).



\## 2. Required Tools



| Tool | Purpose |

|---|---|

| Docker | Container management |

| AWS CLI | Interacting with AWS services |

| kubectl | Managing Kubernetes resources |

| eksctl | Creating and managing EKS clusters |

| Helm | Installing Kubernetes applications and controllers |

| Git | Version control |



\## 3. Kubernetes and AWS Configuration



\- Amazon EKS cluster.

\- AWS Fargate profile.

\- IAM OIDC provider.

\- IAM policy and service account for AWS Load Balancer Controller.

\- AWS Application Load Balancer.



\## 4. Application



\- 2048 Game Kubernetes manifest.

\- Kubernetes Deployment.

\- Kubernetes Service.

\- Kubernetes Ingress.



\## 5. Reference



\[Amazon EKS Documentation](https://docs.aws.amazon.com/eks/)

