# Project 3: EC2 Monitoring & Security Auto-Remediation

This walkthrough outlines building a proactive monitoring and automated incident response workflow on AWS using CloudWatch, GuardDuty, and Lambda.

## Services Used
* Amazon EC2
* Amazon CloudWatch (Alarms & Events)
* Amazon GuardDuty
* AWS Lambda
* AWS IAM & Security Groups

---

### 3.1 Project Overview
Built an automated security monitoring and remediation system to detect unauthorized changes or threats on EC2 instances and respond automatically.

<img width="692" height="367" alt="image" src="https://github.com/user-attachments/assets/81b9580c-308a-4d45-ae31-5853a147e573" />


---

### 3.2 Setting up the AWS Environment
Configured IAM execution roles for Lambda and CloudWatch along with baseline EC2 monitoring settings.

AWS Console -> IAM -> Roles:
*(Screenshot of IAM Roles)*

---

### 3.3 Provisioning & Configuring Target EC2 Instances
Launched and tagged EC2 instances to monitor system metrics, security group changes, and network activity.

AWS Console -> EC2 -> Instances:
*(Screenshot of Running EC2 Instance)*

---

### 3.4 Configuring CloudWatch Alarms & GuardDuty Detection
Set up CloudWatch alarms and GuardDuty threat detection rules to trigger alerts when anomalies or security issues occur.

AWS Console -> CloudWatch -> Alarms:
*(Screenshot of CloudWatch Alarm)*

---

### 3.5 Building the AWS Lambda Auto-Remediation Function
Created a Python Lambda function to automatically isolate compromised instances or revert unauthorized security group modifications.

AWS Console -> Lambda -> Functions:
*(Screenshot of Lambda Function)*

---

### 3.6 Testing & Troubleshooting Automated Incident Response
Simulated a security misconfiguration, inspected CloudWatch Logs, and verified that Lambda automatically remediated the issue.

AWS Console -> CloudWatch -> Log groups:
*(Screenshot of Remediation Logs)*

---

### 3.7 Conclusion and Resource Cleanup
Deleted the Lambda function, CloudWatch alarms, EC2 instances, and IAM roles to prevent ongoing AWS charges.

*(Screenshot of Cleaned-Up Console)*
