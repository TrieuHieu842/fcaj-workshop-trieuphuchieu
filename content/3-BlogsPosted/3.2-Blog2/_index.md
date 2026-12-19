---
title: "Blog 2"
date: 2026-12-18
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# When Serverless Reports No Errors Yet the Job Still Fails: Retry, DLQ, Idempotency, and CloudWatch

- Published Date: 18/12/2026
- AWS Study Group Post Link: <https://www.facebook.com/groups/660548818043427/?multi_permalinks=2374940433270915&locale=vi_VN>

### Summary
This blog post shares practical reliability patterns applied while building a scheduled data-collection and automated newsletter project on AWS. It addresses two common issues when external APIs degrade: silent failures without timely alerts and duplicate processing/emails triggered by retries, showing how Retry, Dead-Letter Queues (DLQ), DynamoDB Idempotency, and CloudWatch monitoring work together.

### Key Takeaways & Technical Points
* Separated Retry and DLQ handling across two layers: EventBridge Scheduler (delivery failures to Lambda, capped at 2 retries with a 1-hour event age) and AWS Lambda asynchronous invocation (runtime execution errors, configured with 0-2 retries and an optional On-failure Destination).
* Highlighted that DLQs do not fix root causes automatically; failed payloads must be inspected before replay.
* Implemented Idempotency in DynamoDB using a composite key (send date, digest ID, recipient) with attribute_not_exists conditional writes, explicit status/expiration handling for ambiguous send outcomes, and TTL cleanup for expired records.
* Configured CloudWatch Alarms with TreatMissingData = notBreaching for idle periods, paired with an independent scheduled completion check (using consistent Asia/Ho_Chi_Minh timezone settings) to catch missed triggers or swallowed exceptions.

### Evidence / Screenshots
![Blog 2 Proof](/images/3-BlogsPosted/blog-2.png)

### References
1. AWS Lambda - How Lambda handles errors and retries with asynchronous invocation: <https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html>
2. Amazon EventBridge Scheduler - Configuring a dead-letter queue: <https://docs.aws.amazon.com/scheduler/latest/UserGuide/configuring-schedule-dlq.html>
3. AWS Well-Architected Framework - Make mutating operations idempotent: <https://docs.aws.amazon.com/wellarchitected/latest/framework/rel04-bp04.html>
4. Amazon DynamoDB - Condition expressions: <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html>
5. Amazon CloudWatch - Configuring how CloudWatch alarms treat missing data: <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/alarms-and-missing-data.html>
