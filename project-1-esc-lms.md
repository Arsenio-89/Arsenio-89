# Project 1: Containerized LMS Migration and Troubleshooting

This walkthrough outlines deploying and troubleshooting a containerized Learning Management System (LMS) on AWS ECS Fargate.

## Services Used
* Amazon ECS (Fargate)
* Amazon ECR
* Application Load Balancer (ALB)
* Amazon CloudWatch
* AWS IAM & Security Groups

---

### 1.1 Project Overview
Recreated EduTech Solutions' containerized LMS deployment on AWS ECS Fargate and resolved container, load balancer, and firewall issues before launch.

<img width="749" height="347" alt="image" src="https://github.com/user-attachments/assets/076f35d1-2d35-4e89-89d3-7abf084f841f" />


---

### 1.2 Setting up the AWS Environment
Configured IAM execution roles and baseline VPC/network settings to support serverless ECS containers and CloudWatch logging.

AWS Console -> IAM -> Roles -> ecsTaskExecutionRole:
<img width="1825" height="787" alt="image" src="https://github.com/user-attachments/assets/7b6f5f17-a32e-4f5d-8a8f-cf344be6f343" />
AWS Console -> VPC -> Create VPC:
<img width="1821" height="669" alt="image" src="https://github.com/user-attachments/assets/335cd4ef-729d-4f5c-b074-ccbf6620baad" />
AWS Console -> VPC -> Security Groups
<img width="1807" height="946" alt="image" src="https://github.com/user-attachments/assets/f708b7c4-d61a-4460-8d6d-772dd7d2d729" />




---

### 1.3 Container Image Preparation for LMS Frontend
Created an Amazon ECR repository, built the LMS frontend Docker image, and pushed it to ECR.

AWS Console -> Amazon ECR -> Repositories:
<img width="836" height="395" alt="image" src="https://github.com/user-attachments/assets/33ceff26-adc4-49cc-98aa-fb69b797aba8" />

Terminal -> Push container image to Amazon ECR
<img width="837" height="235" alt="image" src="https://github.com/user-attachments/assets/0ec3de60-3622-4033-b37c-6a876992f778" />

AWS Console -> Amazon ECR -> Repositories -> edutech-lms-frontend
<img width="845" height="263" alt="image" src="https://github.com/user-attachments/assets/c4fc563c-1fb2-4c7b-9633-24b97bbf03aa" />


---

### 1.4 Deploying the LMS Frontend on ECS Fargate
Created an ECS Fargate cluster, task definition, and service connected to an Application Load Balancer.

AWS Console -> Amazon ECS -> Clusters -> Services:
<img width="1778" height="435" alt="image" src="https://github.com/user-attachments/assets/e510a6ff-3c2c-430a-8f7b-7f322886b9e9" />

<img width="1741" height="703" alt="image" src="https://github.com/user-attachments/assets/97502f03-dbcc-492d-8af0-0b3828a8794c" />


---

### 1.5 Troubleshooting ECS Containers: From Symptoms to Solutions
Diagnosed a continuous container restart loop caused by a misconfigured health check in the task definition, then updated the revision to stabilize the tasks.

AWS Console -> Amazon ECS -> Task Definitions -> Create new revision:
<img width="1421" height="692" alt="image" src="https://github.com/user-attachments/assets/90cc7057-cd7f-4123-bd08-a2f995d0ffc2" />
<img width="1447" height="1248" alt="image" src="https://github.com/user-attachments/assets/7c6bdf5a-e54c-4932-9d1d-148211e9d581" />


---

### 1.6 Troubleshooting and Fixing ALB Configuration Issues
Fixed failing Target Group health checks so the Application Load Balancer could route traffic to healthy ECS tasks.

AWS Console -> EC2 -> Target Groups -> Targets:
<img width="1504" height="341" alt="image" src="https://github.com/user-attachments/assets/e815cd31-9e71-4a1d-9a3a-51f6ab8fbbfb" />
<img width="684" height="127" alt="image" src="https://github.com/user-attachments/assets/4e1d0a83-2d57-4b65-8edc-3792901a293e" />


---

### 1.7 Security Group Configuration Lab: Diagnosing and Fixing ALB Access Issues
Updated inbound rules on the ALB and ECS Security Groups to allow web traffic and verified the live LMS site loaded.

AWS Console -> EC2 -> Security Groups -> Inbound rules:
<img width="1741" height="578" alt="image" src="https://github.com/user-attachments/assets/d95457ff-a426-4fd6-bce9-16e657296461" />
<img width="1742" height="433" alt="image" src="https://github.com/user-attachments/assets/4bfa2b95-7f75-47a2-88ff-1b3162861bfb" />


---

### 1.8 Conclusion and Resource Cleanup
Deleted the ECS service, cluster, ALB, Target Group, and ECR repository to prevent ongoing AWS charges.

**AWS Console -> Amazon ECS -> Clusters (0):**
<img width="1738" height="329" alt="image" src="https://github.com/user-attachments/assets/9a16c3a7-0bf0-459f-b7c3-b29b0cc731fc" />
**AWS Console -> EC2 -> Load Balancers (0):**
<img width="1744" height="657" alt="image" src="https://github.com/user-attachments/assets/23c9761a-2a94-4be1-858a-7623a5a62ed5" />
**AWS Console -> EC2 -> Target Groups (0):**
<img width="1744" height="304" alt="image" src="https://github.com/user-attachments/assets/5d52cf50-2af6-47d2-8ad8-4ef1f089f5e9" />
**AWS Console -> Amazon ECR -> Repositories (0):**

<img width="1744" height="287" alt="image" src="https://github.com/user-attachments/assets/40cacebc-2865-401b-947b-b58493645ac3" />

