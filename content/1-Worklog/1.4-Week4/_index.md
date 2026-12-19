---
title: "Week 4 Worklog"
date: 2026-10-26
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives

* Practice designing a custom VPC with public and private subnets.
* Learn how to assign permissions to EC2 via IAM Roles and review S3 Static Website + CloudFront basics.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Study VPC CIDR allocation, Public/Private Subnets, Route Tables, and Internet Gateways.<br>- Practice:<br>&emsp;+ Create a custom VPC (10.0.0.0/16) with one public subnet and one private subnet<br>&emsp;+ Attach an Internet Gateway, configure the public route table, and clean up the VPC afterward | 26/10/2026 | 27/10/2026 | 1. <https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html><br>2. <https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html> |
| Day 2 | - Learn about IAM Roles for Amazon EC2 (Instance Profiles) instead of storing Access Keys on instances.<br>- Review an overview of AWS Systems Manager Session Manager for secure instance access without opening SSH ports. | 28/10/2026 | 29/10/2026 | 1. <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html><br>2. <https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html> |
| Day 3 | - Review S3 Static Website Hosting and Amazon CloudFront CDN overview.<br>- Read an overview of Amazon Lightsail for simplified virtual private servers. | 30/10/2026 | 30/10/2026 | 1. <https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html><br>2. <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html> |

### Week 4 Achievements

* Configured a custom VPC with separated public/private subnets and understood Route Table vs Security Group responsibilities.
* Understood why IAM Roles (Instance Profiles) are preferred over hardcoded credentials on EC2.
