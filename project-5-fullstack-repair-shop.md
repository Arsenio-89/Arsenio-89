# Project 5: Full-Stack Repair Shop App Deployment & Troubleshooting

This walkthrough outlines deploying and troubleshooting a full-stack repair shop web application across AWS Elastic Beanstalk, RDS, Amplify, and CloudFront.

## Services Used
* AWS Elastic Beanstalk (Node.js Backend)
* Amazon RDS (Database)
* AWS Amplify (React Frontend)
* Amazon CloudFront & S3
* Amazon CloudWatch & IAM

---

### 5.1 Project Overview
Deployed a multi-tier full-stack repair management application and resolved backend, database, and frontend connectivity issues.

<img width="699" height="257" alt="image" src="https://github.com/user-attachments/assets/24de36c1-1919-4d14-ac3e-3a704be15d19" />


---

### 5.2 Setting up the AWS Environment & RDS Database
Configured IAM service roles, security groups, and a relational database instance on Amazon RDS for backend data storage.

AWS Console -> RDS -> Databases:
*(Screenshot of RDS Database)*

---

### 5.3 Deploying the Node.js Backend on Elastic Beanstalk
Deployed the backend application on AWS Elastic Beanstalk and configured environment variables to connect to Amazon RDS.

AWS Console -> Elastic Beanstalk -> Environments:
*(Screenshot of Elastic Beanstalk Environment)*

---

### 5.4 Troubleshooting Backend & Database Issues
Diagnosed environment variable and security group misconfigurations using Elastic Beanstalk and CloudWatch logs until the API reported healthy.

AWS Console -> CloudWatch -> Log groups:
*(Screenshot of Healthy Backend Logs)*

---

### 5.5 Deploying the React Frontend with Amplify & CloudFront
Hosted the React frontend on AWS Amplify, connected it to the Elastic Beanstalk backend, and configured CloudFront for secure content delivery.

AWS Console -> AWS Amplify -> All apps:
*(Screenshot of Working Repair Shop Application)*

---

### 5.6 Conclusion and Resource Cleanup
Terminated the Elastic Beanstalk environment, RDS database, Amplify app, and CloudFront distribution to prevent ongoing AWS charges.

*(Screenshot of Cleaned-Up Console)*
