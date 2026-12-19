---
title: "Week 3 Worklog"
date: 2026-10-19
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives

* Understand basic Amazon EC2 compute setup and SSH connectivity.
* Review default VPC routing, Security Groups, and EBS storage management.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Learn Amazon EC2 basics (AMI, Instance Types, Key Pairs).<br>- Practice:<br>&emsp;+ Launch a Free Tier t2.micro EC2 instance (Amazon Linux) and download the key pair | 19/10/2026 | 19/10/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html> |
| Day 2 | - Learn how EC2 Security Groups control inbound and outbound traffic.<br>- Practice:<br>&emsp;+ Configure Inbound rule (port 22) and connect to the EC2 instance via SSH | 20/10/2026 | 20/10/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html> |
| Day 3 | - Inspect the default VPC components (Subnets, Route Tables, Internet Gateway, Public IP) to understand how EC2 reaches the internet. | 21/10/2026 | 22/10/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/default-vpc.html> |
| Day 4 | - Read an overview of VPC Peering concepts and use-cases. | 23/10/2026 | 23/10/2026 | <https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html> |
| Day 5 | - Practice:<br>&emsp;+ Create and attach an EBS volume to the EC2 instance<br>&emsp;+ Detach volume, delete test volume, and terminate the EC2 instance<br>- Check Billing Console to confirm no unexpected charges. | 24/10/2026 | 24/10/2026 | 1. <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-attaching-volume.html><br>2. <https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-what-is.html> |

### Week 3 Achievements

* Launched and connected to an EC2 instance via SSH, and configured Security Group rules properly.
* Understood how default VPCs route internet traffic via Route Tables and Internet Gateways, and practiced clean resource termination.
