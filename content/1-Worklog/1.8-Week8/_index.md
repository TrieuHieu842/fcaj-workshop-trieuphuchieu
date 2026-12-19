---
title: "Week 8 Worklog"
date: 2026-11-23
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives

* Design a scheduled daily weather notification serverless batch pipeline.
* Study retry mechanisms, Dead-Letter Queues (DLQ), and idempotency patterns.

### Tasks Carried Out This Week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Day 1 | - Define the weather notification batch workflow.<br>- Compare AWS Step Functions vs EventBridge Scheduler + Lambda pricing and complexity; select EventBridge Scheduler + Lambda for the initial workload. | 23/11/2026 | 23/11/2026 | 1. <https://aws.amazon.com/step-functions/pricing/><br>2. <https://aws.amazon.com/eventbridge/pricing/> |
| Day 2 | - Study Lambda asynchronous invocation retries and EventBridge Scheduler DLQ configuration.<br>- Study DynamoDB conditional writes (attribute_not_exists) for idempotency. | 24/11/2026 | 24/11/2026 | 1. <https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html><br>2. <https://docs.aws.amazon.com/scheduler/latest/UserGuide/configuring-schedule-dlq.html><br>3. <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html> |
| Day 3 | - Design the DynamoDB table schema (Subscribers table with district grouping and Idempotency table).<br>- Test calling the external Weather API locally with Python before deploying to Lambda. | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/with-ddb.html> |

### Week 8 Achievements

* Finalized the architecture design for the serverless weather notification pipeline without unnecessary orchestration overhead.
* Completed the DynamoDB schema design and reliability strategy (DLQ + idempotency) for implementation in Week 9.
