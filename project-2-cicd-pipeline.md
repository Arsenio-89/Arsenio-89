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

<img width="714" height="321" alt="image" src="https://github.com/user-attachments/assets/7f92b5c9-11fa-4274-9ef0-0961f297f4ec" />



---

### 2.2 Setting up the AWS Environment
Configured IAM service roles for CodePipeline, CodeDeploy, and EC2 along with security group rules allowing HTTP web traffic.

AWS Console -> IAM -> Roles:
<img width="1742" height="268" alt="image" src="https://github.com/user-attachments/assets/e5276e6c-f37a-4dd3-8d5c-fbdac9591466" />

<img width="1743" height="321" alt="image" src="https://github.com/user-attachments/assets/59281b7d-e8d6-4fb4-93e1-7d560b7e3e77" />

<img width="1727" height="294" alt="image" src="https://github.com/user-attachments/assets/8bce6006-fbd1-4cf8-913f-98d19077d5b2" />


---

### 2.3 Source Control: GitHub Repository Configuration
Forked the starter repository, built the production React frontend, and added the `appspec.yml` and deployment lifecycle scripts to GitHub.

GitHub -> Arsenio-89/ztc-projects:
<img width="1771" height="167" alt="image" src="https://github.com/user-attachments/assets/07076e63-3493-43dd-8af4-a63a997bb708" />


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



