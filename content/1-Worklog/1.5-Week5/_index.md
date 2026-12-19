---
title: "Week 5 Worklog"
date: 2026-11-02
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives

* Explore managed relational databases (Amazon RDS) and caching concepts.
* Get started with AWS Lambda and CloudWatch Logs for serverless workloads.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Compare managed Amazon RDS with self-hosted databases on EC2.<br>- Practice:<br>&emsp;+ Provision a Free Tier RDS MySQL instance to inspect endpoint and Security Group configuration<br>&emsp;+ Delete the RDS instance without final snapshot after verification | 02/11/2026 | 03/11/2026 | <https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_GettingStarted.CreatingConnecting.MySQL.html> |
| Day 2 | - Read an overview of Amazon ElastiCache (Redis and Memcached) and basic caching patterns. | 04/11/2026 | 04/11/2026 | <https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html> |
| Day 3 | - Learn AWS Lambda fundamentals (event-driven execution, event and context objects, handler structure).<br>- Practice:<br>&emsp;+ Create a sample Python Lambda function in the Console<br>&emsp;+ Configure a JSON test event and invoke the function | 05/11/2026 | 05/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/lambda-python.html> |
| Day 4 | - Learn how AWS Lambda integrates with Amazon CloudWatch Logs.<br>- Practice:<br>&emsp;+ Inspect execution logs in CloudWatch Log Groups (/aws/lambda/...)<br>&emsp;+ Review basic Lambda metrics (Invocations, Duration, Errors) | 06/11/2026 | 07/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html> |

### Week 5 Achievements

* Understood the setup workflow and cleanup considerations for managed RDS instances.
* Built and tested a basic Python AWS Lambda function and verified execution logs in CloudWatch.
