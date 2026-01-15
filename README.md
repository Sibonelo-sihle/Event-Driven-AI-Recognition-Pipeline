# Serverless AI Image Analyzer

A cloud-native application that uses Computer Vision to automatically label images uploaded to an S3 bucket and store the results in a NoSQL database.

## 🏗️ Architecture
![Architecture Diagram](./images/architecture-diagram.png)

## 🛠️ How It Works
1. **Trigger:** An image is uploaded to an **Amazon S3** bucket.
2. **Compute:** S3 triggers an **AWS Lambda** function (Python) via Event Notifications.
3. **Intelligence:** The Lambda function calls **Amazon Rekognition** to detect objects and labels.
4. **Persistence:** The detected labels are saved into **Amazon DynamoDB** for future querying.

## 🚀 Key Learning Objectives
- Implementing event-driven workflows in AWS.
- Granting least-privilege permissions using **IAM Policies**.
- Integrating Managed AI Services (Rekognition) into custom applications.
- Managing NoSQL data structures.
