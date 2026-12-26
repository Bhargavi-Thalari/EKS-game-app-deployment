\# Kubernetes End-to-End Deployment on AWS EKS – 2048 Game



\## Project Overview



This project demonstrates the end-to-end deployment of the 2048 web application on Amazon Elastic Kubernetes Service (EKS).



The application is deployed using Kubernetes manifests and exposed publicly through an AWS Application Load Balancer using the AWS Load Balancer Controller.



\## Technologies Used



\- Amazon Web Services (AWS)

\- Amazon EKS

\- AWS Fargate

\- Kubernetes

\- Docker

\- kubectl

\- eksctl

\- AWS CLI

\- Helm

\- IAM and OIDC

\- AWS Application Load Balancer



\## Architecture and Workflow



1\. Installed and configured the required DevOps tools.

2\. Created an Amazon EKS cluster.

3\. Configured kubectl to connect to the EKS cluster.

4\. Created an AWS Fargate profile.

5\. Deployed the 2048 application using Kubernetes YAML manifests.

6\. Configured IAM OIDC provider and IAM policies.

7\. Installed Helm and configured the EKS Helm repository.

8\. Installed AWS Load Balancer Controller.

9\. Configured Kubernetes Ingress.

10\. Exposed the application using an AWS Application Load Balancer.

11\. Verified the deployment and accessed the 2048 game through the ALB DNS endpoint.



\## Project Configuration



| Configuration | Value |

|---|---|

| EKS Cluster Name | demo-cluster |

| AWS Region | us-east-1 |

| Fargate Profile | alb-sample-app |

| Kubernetes Namespace | game-2048 |

| Application | 2048 Game |

| Load Balancer | Application Load Balancer |



\## Project Structure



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

│   └── 2048\_full.yaml

│

└── screenshots/

&#x20;   ├── 01-prerequisites.png

&#x20;   ├── 02-cluster-creation.png

&#x20;   ├── 03-iam-configuration.png

&#x20;   ├── 04-2048-game.png

&#x20;   ├── 05-helm-alb-verification.png

&#x20;   ├── 06\_Plicies\_creation.png

&#x20;   └── 07-deployment-verification.png

```



\## Implementation Screenshots



\### 1. Prerequisites and Tool Verification



Verified Docker, Minikube, kubectl, eksctl and AWS CLI installations.



!\[Prerequisites](screenshots/01-prerequisites.png)



\### 2. Amazon EKS Cluster Creation



Created the EKS cluster named `demo-cluster` in the `us-east-1` region.



!\[Cluster Creation](screenshots/02-cluster-creation.png)



\### 3. IAM and OIDC Configuration



Configured IAM OIDC integration for the AWS Load Balancer Controller.



!\[IAM Configuration](screenshots/03-iam-configuration.png)



\### 4. 2048 Application Deployment



Deployed and accessed the 2048 game application.



!\[2048 Game](screenshots/04-2048-game.png)



\### 5. Helm and AWS Load Balancer Controller Verification



Installed Helm and verified the AWS Load Balancer Controller deployment.



!\[Helm and ALB Verification](screenshots/05-helm-alb-verification.png)



\### 6. IAM Policy Creation



Created the IAM policy required for the AWS Load Balancer Controller.



!\[IAM Policy Creation](screenshots/06\_Plicies\_creation.png)



\### 7. Kubernetes Deployment Verification



Verified the AWS Load Balancer Controller and Kubernetes Ingress resources.



!\[Deployment Verification](screenshots/07-deployment-verification.png)



\## Learning Outcomes



\- Understanding Amazon EKS and Kubernetes architecture.

\- Deploying applications using Kubernetes manifests.

\- Working with AWS Fargate profiles.

\- Understanding IAM roles, policies and OIDC.

\- Installing Kubernetes components using Helm.

\- Configuring AWS Load Balancer Controller.

\- Exposing applications using Kubernetes Ingress.

\- Deploying and managing containerized applications on AWS.



\## References



\- Learning Repository: https://github.com/iam-veeramalla/aws-devops-zero-to-hero/tree/main/day-22

\- Tutorial: Kubernetes End-to-End Implementation on EKS by Abhishek Veeramalla.

\- AWS EKS Documentation: https://docs.aws.amazon.com/eks/



\---



\*\*Project Domain:\*\* Cloud Computing and DevOps



\*\*Platform:\*\* Amazon Web Services

