
# Cloud File Upload and Notification System

## Project Overview

The **Cloud File Upload and Notification System** is an AWS-based cloud application that allows authorized users to upload documents through a web interface. Uploaded files are stored securely in Amazon S3, and an automatic email notification is sent to the administrator through Amazon SNS whenever a new file is uploaded successfully.

The entire AWS infrastructure is provisioned and managed using AWS CloudFormation.

## Architecture

The project uses the following AWS services:

- **Amazon EC2** – Hosts the Flask web application.
- **Amazon S3** – Stores uploaded files securely.
- **Amazon SNS** – Sends automatic email notifications.
- **AWS IAM** – Manages secure permissions between AWS services.
- **AWS CloudFormation** – Provisions and manages the infrastructure.
- **Amazon VPC** – Provides network isolation and connectivity.

## Technologies Used

- AWS CloudFormation (YAML)
- Amazon EC2
- Amazon S3
- Amazon SNS
- AWS IAM
- Python Flask
- Boto3
- HTML and CSS
- Gunicorn
- Apache2
- Linux

## Application Workflow

1. The user opens the application using the EC2 public IP address.
2. The user selects a document to upload.
3. Flask receives the uploaded file.
4. Boto3 transfers the file to the private Amazon S3 bucket.
5. Amazon S3 generates an object creation event.
6. S3 publishes the event to the SNS topic.
7. SNS sends an email notification to the confirmed subscriber.

## Key Features

- Browser-based file upload.
- Secure Amazon S3 storage.
- Automatic email notifications using SNS.
- CloudFormation-based infrastructure deployment.
- IAM role-based access without hardcoded AWS credentials.
- File type and size validation.
- Unique file object names.
- Infrastructure updates using CloudFormation Change Sets.
- Infrastructure drift detection and resolution.

## Security Features

- S3 Block Public Access enabled.
- Server-side encryption using SSE-S3.
- IAM least-privilege permissions.
- HTTP access restricted to an authorized IP address.
- IMDSv2 required for EC2.
- No hardcoded AWS access keys.

## AWS Region

US East (N. Virginia) – `us-east-1`

## Screenshots

Project screenshots will be added here.

### 1. AWS CloudFormation Stack
![CloudFormation Stack](screenshots/cloudformation-stack.png)

### 2. EC2 Instance
![EC2 Instance](screenshots/ec2-instance.png)

### 3. S3 Bucket
![S3 Bucket](screenshots/s3-bucket.png)

### 4. SNS Email Notification
![SNS Notification](screenshots/sns-notification.png)

### 5. File Upload Application
![File Upload Application](screenshots/file-upload-app.png)

### 6. Successful File Upload
![Successful Upload](screenshots/successful-upload.png)

### 7. CloudFormation Change Set
![Change Set](screenshots/change-set.png)

### 8. Drift Detection
![Drift Detection](screenshots/drift-detection.png)

## Learning Outcomes

- Understanding Infrastructure as Code (IaC).
- Deploying AWS resources using CloudFormation.
- Integrating EC2, S3 and SNS.
- Implementing secure IAM permissions.
- Automating application deployment using EC2 User Data.
- Managing infrastructure changes using Change Sets.
- Identifying configuration differences using Drift Detection.

## Project Status

AWS CloudFormation-based cloud file upload and notification project.

---

**Developed as an AWS Cloud Computing Project.**