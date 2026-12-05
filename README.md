<h1>Hello I'm <a href="https://www.linkedin.com/in/arsenio-sylvester89/">Arsenio Sylvester</a> an IT and Cybersecurity Project Portfolio</a>☺</h1>

<h2>🖥️ Information Technology Projects🖥</h2>

- <b> osTicket: Creating a Ticketing System for Help Desk </b>
  - [osTicket: Prerequisites and Installation](https://github.com/Arsenio-89/osticket-prereqs)
  - [osTicket: Post-Installation Configuration](https://github.com/Arsenio-89/post-install-config)
  - [osTicket: Ticket Lifecycle Examples](https://github.com/Arsenio-89/ticket-lifecycle)
- <b>Microsoft Azure</b>
  - [Setting Up Active Directory using Azure VMs](https://github.com/Arsenio-89/configure-ad)
  - [Network Security Groups (NSGs) and Inspecting Network Protocols with Wireshark](https://github.com/Arsenio-89/azure-network-protocols)
- <b>Virtual Private Network</b>
  - [VPN Setup in Virtual Machine ](https://github.com/Arsenio-89/Setting-UP-A-VPN
)


[<img align="left" alt="Josh | LinkedIn" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/linkedin.svg" />][linkedin]

[linkedin]:https://www.linkedin.com/in/arsenio-sylvester89/


<!--
<img width="35" alt="image" src="https://github.com/user-attachments/assets/2f41c7cd-5ea8-4475-b451-a37161b6c3fb"> 
<img width="35" alt="image" src="https://github.com/user-attachments/assets/77649969-9910-4994-8b96-74a116cfb2a8">
-->


 
## ⚠️ Vulnerability Management Projects

- **[Vulnerability Management Program Implementation](https://github.com/Arsenio-89/vulnerability-management-program)**
- **[Programmatic Vulnerability Remediations (PowerShell, BASH, & Shell Commands)](https://github.com/Arsenio-89/programmatic-vulnerability-remediations)**

## 🚨 Threat Hunting and Security Operations

- **[Threat Hunting Scenario (Tor Browser Usage)](https://github.com/Arsenio-89/threat-hunting-scenario-tor)**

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

*(Screenshot of Architecture Diagram)*

---

### 1.2 Setting up the AWS Environment
Configured IAM execution roles and baseline VPC/network settings to support serverless ECS containers and CloudWatch logging.

AWS Console -> IAM -> Roles -> ecsTaskExecutionRole:
*(Screenshot of IAM Role)*

---

### 1.3 Container Image Preparation for LMS Frontend
Created an Amazon ECR repository, built the LMS frontend Docker image, and pushed it to ECR.

AWS Console -> Amazon ECR -> Repositories:
*(Screenshot of Docker image inside ECR)*

---

### 1.4 Deploying the LMS Frontend on ECS Fargate
Created an ECS Fargate cluster, task definition, and service connected to an Application Load Balancer.

AWS Console -> Amazon ECS -> Clusters -> Services:
*(Screenshot of ECS Service deployment)*

---

### 1.5 Troubleshooting ECS Containers: From Symptoms to Solutions
Diagnosed a continuous container restart loop caused by a misconfigured health check in the task definition, then updated the revision to stabilize the tasks.

AWS Console -> Amazon ECS -> Task Definitions -> Create new revision:
*(Screenshot of fixed health check & RUNNING task)*

---

### 1.6 Troubleshooting and Fixing ALB Configuration Issues
Fixed failing Target Group health checks so the Application Load Balancer could route traffic to healthy ECS tasks.

AWS Console -> EC2 -> Target Groups -> Targets:
*(Screenshot of Healthy targets)*

---

### 1.7 Security Group Configuration Lab: Diagnosing and Fixing ALB Access Issues
Updated inbound rules on the ALB and ECS Security Groups to allow web traffic and verified the live LMS site loaded.

AWS Console -> EC2 -> Security Groups -> Inbound rules:
*(Screenshot of working LMS web page)*

---

### 1.8 Conclusion and Resource Cleanup
Deleted the ECS service, cluster, ALB, Target Group, and ECR repository to prevent ongoing AWS charges.

*(Screenshot of cleaned-up ECS dashboard)*
<hr/>

## 🤳 Connect With Me

[<img align="left" alt="___________ | YouTube" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/youtube.svg" />][youtube]
[<img align="left" alt="___________ | Twitter" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/twitter.svg" />][twitter]
[<img align="left" alt="___________ | LinkedIn" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/linkedin.svg" />][linkedin]
[<img align="left" alt="___________ | Instagram" width="22px" src="https://cdn.jsdelivr.net/npm/simple-icons@v3/icons/instagram.svg" />][instagram]

[twitter]: https://twitter.com/___________
[youtube]: https://www.youtube.com/c/___________
[instagram]: https://www.instagram.com/___________
[linkedin]: https://linkedin.com/in/___________

<!--
<img width="35" alt="image" src="https://github.com/user-attachments/assets/2f41c7cd-5ea8-4475-b451-a37161b6c3fb"> 
<img width="35" alt="image" src="https://github.com/user-attachments/assets/77649969-9910-4994-8b96-74a116cfb2a8">
-->
