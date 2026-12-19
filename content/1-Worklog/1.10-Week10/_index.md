---
title: "Week 10 Worklog"
date: 2026-12-03
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives

* Review CloudWatch Logs retention, alarm setup, and Free Tier cost tracking.
* Standardize the Hugo internship report repository against FCAJ requirements.
* Start the AgriPulse project (TV1 – Cloud Data Engineer) with AWS SAM and SourceData design.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Review CloudWatch Log Group retention settings and email alarm configuration for Lambda errors.<br>- Check Billing and Free Tier usage to verify current test workload costs. | 03/12/2026 | 03/12/2026 | 1. <https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html><br>2. <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html><br>3. <https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/tracking-free-tier-usage.html> |
| Day 2 | - Review the FCAJ grading rubric across Worklog, Blogs, Events, Proposal, and Workshop.<br>- Review the AWS Well-Architected Framework pillars for workshop compliance. | 04/12/2026 | 04/12/2026 | <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> |
| Day 3 | - Update the Hugo report repository, attach Blog 1 evidence/links, and standardize weekly worklogs with official AWS documentation references. | 05/12/2026 | 05/12/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html> |
| Day 4 | - Learn AWS SAM / CloudFormation basics and IAM PassRole for multi-member deployment.<br>- Finalize AgriPulse schema v1, check price/weather API coverage and permissions. | 06/12/2026 | 07/12/2026 | 1. <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html><br>2. <https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html><br>3. <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html> |
| Day 5 | - Learn DynamoDB Streams, TTL, and On-Demand RRU/WRU.<br>- Build DEV stack agripulse-dev-tv1 (SourceData table, DataCollector Lambda, EventBridge Scheduler) with fixtures. | 08/12/2026 | 09/12/2026 | 1. <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html><br>2. <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html> |

### Week 10 Achievements

* Verified that earlier test workloads stayed within AWS Free Tier and budget limits.
* Standardized the Hugo worklog structure and Blog 1 records up to 05/12/2026.
* Initialized the TV1 DEV stack and DataCollector pipeline for AgriPulse.
