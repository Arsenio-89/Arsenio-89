# Project 4: Serverless Contact Form Workflow & Debugging

This walkthrough outlines deploying and troubleshooting a serverless web contact form using API Gateway, AWS Lambda, DynamoDB, and SNS.

## Services Used
* Amazon API Gateway
* AWS Lambda
* Amazon DynamoDB
* Amazon SNS
* Amazon CloudWatch & IAM

---

### 4.1 Project Overview
Deployed a serverless backend workflow to process contact form submissions, store records in DynamoDB, and send email notifications via SNS.

<img width="671" height="310" alt="image" src="https://github.com/user-attachments/assets/aafbda01-b619-45b9-b3ae-ec7ef45b0789" />


---

### 4.2 Setting up the AWS Environment
Configured IAM execution permissions allowing Lambda to write to DynamoDB, publish to SNS, and send logs to CloudWatch.

AWS Console -> IAM -> Roles:
*(Screenshot of IAM Roles)*

---

### 4.3 Creating the DynamoDB Table & SNS Topic
Provisioned a DynamoDB table to store form submissions and configured an Amazon SNS topic with email subscriptions for alerts.

AWS Console -> DynamoDB -> Tables:
*(Screenshot of DynamoDB Table)*

---

### 4.4 Building the Lambda Function & API Gateway Endpoint
Connected a REST API endpoint in API Gateway to a backend Lambda function to handle incoming HTTP POST requests.

AWS Console -> API Gateway -> APIs:
*(Screenshot of API Gateway Endpoint)*

---

### 4.5 Troubleshooting Broken Serverless Workflow Issues
Diagnosed IAM permission errors, CORS/API Gateway integration issues, and Lambda runtime failures using CloudWatch Logs.

AWS Console -> CloudWatch -> Log groups:
*(Screenshot of CloudWatch Error & Fix)*

---

### 4.6 End-to-End Verification
Tested live form submissions and confirmed data persisted in DynamoDB while email notifications delivered via SNS.

AWS Console -> DynamoDB -> Explore items:
*(Screenshot of Saved Item & Notification)*

---

### 4.7 Conclusion and Resource Cleanup
Deleted the API Gateway, Lambda function, DynamoDB table, and SNS topic to prevent ongoing AWS charges.

*(Screenshot of Cleaned-Up Console)*
