---
title: "Week 11 Worklog"
date: 2026-12-10
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives

* Integrate the TV1 INT stack (agripulse-int-data) with TV2 and complete backfill and data reliability controls.
* Review overview concepts of remaining AgriPulse services (CloudFront OAC, API Gateway HTTP API, DynamoDB Transactions, SQS scaling, Amazon SES), attend Event 2, and run integration testing.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Deploy agripulse-int-data and hand over SourceTableName, SourceTableArn, and SourceStreamArn to TV2.<br>- Review other teams' AWS services in AgriPulse (CloudFront OAC for private S3, API Gateway HTTP API CORS, DynamoDB Transactions, Lambda SQS scaling, Amazon SES Sandbox). | 10/12/2026 | 11/12/2026 | 1. <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html><br>2. <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html><br>3. <https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html><br>4. <https://docs.aws.amazon.com/ses/latest/dg/Welcome.html> |
| Day 2 | - Attend Event 2 (Cloud Mastery x FCAJ - CloudOps in Practice) at Bitexco.<br>- Run historical backfill, validate HEALTH, LATEST, and SNAPSHOT records, retry behavior, 30-day TTL, and enable scheduled EventBridge triggers under control. | 12/12/2026 | 13/12/2026 | 1. <https://docs.aws.amazon.com/lambda/latest/dg/services-dynamodb-errors.html><br>2. <https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule.html> |
| Day 3 | - Execute integration test scenarios, verify CloudWatch Logs, Metrics, and Alarms, and collect TV1 usage metrics for AWS Pricing Calculator. | 14/12/2026 | 15/12/2026 | 1. <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html><br>2. <https://calculator.aws/> |
| Day 4 | - Review TV1 IAM least-privilege roles and inspect DEV/INT actual costs in Billing and Cost Explorer. | 16/12/2026 | 16/12/2026 | <https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/billing-what-is.html> |

### Week 11 Achievements

* Integrated agripulse-int-data into the shared INT flow and verified data quality, retries, and CloudWatch monitoring.
* Attended Event 2, understood the end-to-end AgriPulse AWS service stack, and prepared cost and test evidence.
