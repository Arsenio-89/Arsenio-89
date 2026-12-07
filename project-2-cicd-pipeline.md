# Project 2: Automated CI/CD Pipeline for GlobalMart E-Commerce

This walkthrough outlines building, configuring, and troubleshooting an automated CI/CD deployment pipeline on AWS for the GlobalMart e-commerce frontend.

## Services Used
* Git & GitHub
* AWS CodePipeline
* AWS CodeBuild / CodeDeploy
* Amazon EC2 & Nginx
* AWS IAM & Security Groups

---

### 2.1 Project Overview
Built an automated CI/CD pipeline to deploy updates from GitHub directly to an EC2 web server hosting the GlobalMart e-commerce application.

<img width="1825" height="787" alt="image" src="https://github.com/user-attachments/assets/6d7d160f-1da4-4146-b3af-5cdc80242eae" />


---

### 2.2 Setting up the AWS Environment
Configured IAM service roles for CodePipeline, CodeDeploy, and EC2 along with security group rules allowing HTTP web traffic.

AWS Console -> IAM -> Roles:
*(Screenshot of IAM Roles)*

---

### 2.3 Source Control: GitHub Repository Configuration
Forked the starter repository, built the production React frontend, and added the `appspec.yml` and deployment lifecycle scripts to GitHub.

GitHub -> Arsenio-89/ztc-projects:
*(Screenshot of GitHub Repository)*

---

### 2.4 Provisioning the Target EC2 Web Server
Launched an Amazon EC2 instance with the CodeDeploy agent installed and tagged for automated deployment targeting.

AWS Console -> EC2 -> Instances:
*(Screenshot of Running EC2 Instance)*

---

### 2.5 Configuring AWS CodeDeploy
Created a CodeDeploy application and deployment group linked to the tagged EC2 instance and IAM service role.

AWS Console -> CodeDeploy -> Applications:
*(Screenshot of CodeDeploy Deployment Group)*

---

### 2.6 Building the AWS CodePipeline
Connected the GitHub source stage to the CodeDeploy deployment stage in CodePipeline to automate releases on every code push.

AWS Console -> CodePipeline -> Pipelines:
*(Screenshot of CodePipeline Stages)*

---

### 2.7 Troubleshooting & Testing Automated Deployments
Diagnosed deployment logs, verified automated Nginx updates after pushing a change to GitHub, and confirmed the live GlobalMart storefront loaded.

AWS Console -> CodeDeploy -> Deployments:
*(Screenshot of Working GlobalMart Website)*

---

### 2.8 Conclusion and Resource Cleanup
Deleted the CodePipeline, CodeDeploy application, EC2 instance, and associated IAM roles to prevent ongoing AWS charges.



