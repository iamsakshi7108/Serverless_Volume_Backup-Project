# Volume_Backup Project

## Project Overview

This project provides an automated solution for creating Amazon EC2 volume snapshots using AWS Lambda, Amazon SNS, and EventBridge Rules. It creates snapshots of attached volumes on a defined schedule and sends notifications for successful or failed backup operations.

## Features

1.Automatically finds and backs up EBS volumes.

2.Error handling with SNS notifications.

3.Fully serverless—no servers to manage.

## Architecture Flow 

- EventBridge Rule triggers Lambda on a schedule.

- Lambda Function identifies EC2 instances, creates snapshots.

- SNS Topic receives success or failure messages.

- User receives notifications via email/SMS.

![](./Pictures/Volume_Backup.drawio.png)

## Step-by-Step Workflow

### Step-1: Create one EC2 Instance

![](./Pictures/1.png)

### Step-2: Create one Lambda function

![](./Pictures/2.png)

### Step-3: Upload the Lambda function that creates snapshots

![](./Pictures/3.png)

### Step-4: Configure Lambda environment variables (e.g., retention days).
 
 ![](./Pictures/4.png)
 
- Create an IAM role for Lambda with EC2 and SNS permissions.

### Step-5:Create an EventBridge Rule to schedule the snapshot process

![](./Pictures/5.png)

### Step-6: Trigger the Lambda function

![](./Pictures/7.png)

### Step-7: Check Snapshot is created

![](./Pictures/8.png)

## Conclusion

This project provides an automated, reliable, and scalable approach to creating EC2 EBS snapshots using Lambda, EventBridge, and SNS. By eliminating manual snapshot creation and adding notifications, it enhances backup consistency and operational visibility. You can easily extend this solution with retention policies, multi-region backups, or deeper monitoring based on your needs.

### Contributing

Pull requests are welcome! Feel free to submit issues or improvements.
