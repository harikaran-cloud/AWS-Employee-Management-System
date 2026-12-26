# 🚀 AWS Employee Management System – Two-Tier Architecture

## 📌 Project Overview

Designed and implemented an Employee Management System on AWS using a two-tier cloud architecture.

The application allows users to register employees, store employee records in a MySQL database, and upload employee profile photos to Amazon S3.

This hands-on project demonstrates cloud infrastructure deployment, networking, database connectivity, object storage, and IAM-based access management.

## 🎯 Project Objectives

- Deploy a Python Flask web application on Amazon EC2.
- Build a custom VPC with public and private subnets.
- Store employee records using Amazon RDS MySQL.
- Store employee photos and documents using Amazon S3.
- Implement IAM roles and policies for controlled access.
- Restrict unauthorized public access to database and storage resources.

## 🏗️ Architecture Diagram

![AWS Architecture](architecture.png)

## ☁️ AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon VPC | Isolated cloud network |
| Amazon EC2 | Application server |
| Amazon RDS | MySQL employee database |
| Amazon S3 | Employee file storage |
| AWS IAM | Roles and access permissions |
| Internet Gateway | Internet connectivity |
| Route Tables | Network traffic routing |
| Security Groups | Network access control |

## 🛠️ Technologies Used

- AWS Cloud
- Python Flask
- MySQL
- Linux
- HTML and CSS
- JSON
- Windows PowerShell
- GitHub

## ⚙️ Project Implementation

### 01. VPC Configuration

- Created a custom VPC with CIDR 10.0.0.0/16.
- Configured public and private subnets.
- Configured route tables and Internet Gateway.

### 02. EC2 Application Server

- Launched an EC2 instance in the public subnet.
- Configured security groups and network access.
- Deployed the Python Flask application.
- Accessed the application through port 5000.

### 03. RDS MySQL Database

- Created an Amazon RDS MySQL database.
- Configured private database connectivity.
- Allowed MySQL port 3306 from the application security group.
- Stored and retrieved employee records using SQL queries.

### 04. Amazon S3 Storage

- Created an S3 bucket for employee files.
- Stored employee profile photos.
- Organized uploaded files using S3 prefixes.
- Restricted direct public access.

### 05. IAM Role and Policy

- Created an IAM role for Amazon EC2.
- Configured a custom S3 access policy.
- Enabled authorized EC2-to-S3 access.
- Applied the principle of least privilege.

### 06. Application Deployment

- Deployed the Employee Management System.
- Tested employee registration.
- Verified database records.
- Verified employee photo storage in Amazon S3.

### 07. Security and Connectivity Testing

- Verified EC2 security group rules.
- Tested database connectivity.
- Performed network diagnostics using PowerShell.
- Verified S3 access restrictions through an AccessDenied response.

## 🔄 Application Workflow

1. User accesses the application through a web browser.
2. Amazon EC2 processes requests using Python Flask.
3. Amazon RDS MySQL stores and retrieves employee records.
4. Amazon S3 stores employee profile photos and files.
5. IAM roles and policies control EC2-to-S3 access.

## 🔐 Security Implementation

- Public and private subnet isolation.
- Private RDS database access.
- Security group-based traffic control.
- IAM role-based S3 access.
- Restricted direct public access to S3 objects.

## 📸 Project Screenshots

- Architecture Diagram
- Employee Management System Output
- VPC Resource Map
- EC2 Instance Configuration
- Security Group Rules
- S3 Bucket Configuration
- Employee Profile Photo Storage
- IAM Role and Policy
- MySQL Database Records
- S3 AccessDenied Verification
- RDS Database Configuration
- Network Connectivity Testing

## 📚 Key Learnings

- AWS Two-Tier Architecture
- Cloud Networking and VPC
- EC2 Application Deployment
- RDS MySQL Database Connectivity
- Amazon S3 Object Storage
- IAM Roles and Policies
- Network Security
- Cloud Infrastructure Troubleshooting

## 🚀 Future Enhancements

- Application Load Balancer
- Auto Scaling Group
- Amazon CloudWatch Monitoring
- HTTPS and SSL/TLS
- CI/CD Pipeline using Jenkins
- Infrastructure as Code using Terraform

## 💰 Cost Management

AWS resources were cleaned up after project testing to avoid unnecessary cloud charges.

## 👨‍💻 Author

**Harikaran**

AWS Cloud | Cloud Engineering | DevOps

GitHub: https://github.com/HARIKARAN-CLOUD

---

⭐ This project was developed as part of my hands-on AWS Cloud and DevOps learning journey.
