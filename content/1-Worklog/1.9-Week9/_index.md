---
title: "Week 9 Worklog"
date: 2026-11-26
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives

* Deploy and configure core services for the serverless weather notification project.
* Write and publish a technical blog post related to the project architecture.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Practice:<br>&emsp;+ Create the DynamoDB Subscribers table with sparse GSI (active_district as PK, user_id as SK) and the Idempotency table | 26/11/2026 | 26/11/2026 | 1. <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/gsi-throttling.html><br>2. <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-indexes-general.html> |
| Day 2 | - Practice:<br>&emsp;+ Deploy the Lambda batch processor grouping subscribers by district, reducing Weather API calls from 25 down to 3 on a 25-subscriber / 3-district test dataset | 27/11/2026 | 27/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html> |
| Day 3 | - Draw the architecture diagram in draw.io.<br>- Write and publish Blog 1 (Designing a Serverless Batch Pipeline with EventBridge Scheduler and DynamoDB GSI) to AWS Study Group VN. | 27/11/2026 | 28/11/2026 | 1. <https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html><br>2. [Blog 1 Post](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351171968981095&locale=vi_VN) |
| Day 4 | - Configure EventBridge Scheduler on a daily 06:30 Vietnam time (Asia/Ho_Chi_Minh) schedule with Flexible time window OFF.<br>- Test attribute_not_exists claim records to verify duplicate invocations are skipped safely. | 29/11/2026 | 30/11/2026 | <https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule.html> |
| Day 5 | - Review and restrict the Lambda execution IAM Role to least-privilege access on the required DynamoDB tables and CloudWatch Logs. | 01/12/2026 | 02/12/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html> |

### Week 9 Achievements

* Implemented the core EventBridge Scheduler -> Lambda -> DynamoDB batch pipeline and reduced external Weather API calls through district-level grouping.
* Completed and published Blog 1 with an architecture diagram to the AWS Study Group VN community.
