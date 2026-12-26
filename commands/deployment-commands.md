\# Kubernetes EKS Deployment Commands



This document contains the major commands used during the deployment of the 2048 Game application on Amazon EKS.



\## 1. Verify Prerequisites



```bash

docker --version

kubectl version --client

eksctl version

aws --version

helm version

```



\## 2. Configure AWS CLI



```bash

aws configure

```



Verify AWS identity:



```bash

aws sts get-caller-identity

```



\## 3. Create EKS Cluster



```bash

eksctl create cluster --name demo-cluster --region us-east-1

```



Update kubeconfig:



```bash

aws eks update-kubeconfig --name demo-cluster --region us-east-1

```



Verify cluster connection:



```bash

kubectl get nodes

```



\## 4. Create Fargate Profile



```bash

eksctl create fargateprofile \\

&#x20;   --cluster demo-cluster \\

&#x20;   --region us-east-1 \\

&#x20;   --name alb-sample-app \\

&#x20;   --namespace game-2048

```



\## 5. Deploy the 2048 Application



Apply the Kubernetes manifest:



```bash

kubectl apply -f 2048\_full.yaml

```



Check Kubernetes resources:



```bash

kubectl get pods -n game-2048

kubectl get svc -n game-2048

kubectl get ingress -n game-2048

```



\## 6. Configure IAM OIDC



```bash

eksctl utils associate-iam-oidc-provider \\

&#x20;   --cluster demo-cluster \\

&#x20;   --region us-east-1 \\

&#x20;   --approve

```



\## 7. Install AWS Load Balancer Controller



Add the EKS Helm repository:



```bash

helm repo add eks https://aws.github.io/eks-charts

```



Update Helm repositories:



```bash

helm repo update

```



Verify Helm repositories:



```bash

helm repo list

```



\## 8. Verify Load Balancer Controller



```bash

kubectl get deployment -n kube-system

```



Check Ingress:



```bash

kubectl get ingress -n game-2048

```



\## 9. Verify Application



```bash

kubectl get all -n game-2048

```



Get the Ingress address:



```bash

kubectl get ingress -n game-2048

```



Open the generated ALB DNS address in a web browser to access the 2048 game.



\---



\*\*Note:\*\* These are the main workflow commands. Some steps require additional IAM policy, service account and Helm installation commands depending on the AWS Load Balancer Controller configuration.

