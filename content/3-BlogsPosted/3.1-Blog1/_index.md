---
title: "Blog 1"
date: 2026-11-27
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# Designing a Serverless Batch Pipeline with EventBridge Scheduler and DynamoDB GSI: Architecture Decisions from Implementation

- **Published Date:** 27/11/2026
- **AWS Study Group Post Link:** <https://www.facebook.com/groups/660548818043427/?multi_permalinks=2351171968981095&locale=vi_VN>

### Summary
This blog post presents the architecture design of a serverless batch pipeline for sending scheduled daily weather notifications to subscribed users. Based on hands-on implementation, it analyzes key architectural decisions: choosing Amazon EventBridge Scheduler over AWS Step Functions, designing retry and idempotency mechanisms, optimizing a DynamoDB Global Secondary Index (GSI) around access patterns, and reducing Weather API calls by grouping subscribers by district. The goal is to build a simple, cost-effective, and scalable system while proactively addressing reliability and scalability bottlenecks early.

### Key Takeaways & Technical Points
* Selected **Amazon EventBridge Scheduler** with **AWS Lambda** instead of Step Functions based on actual workload complexity, configured on a recurring Vietnam timezone schedule.
* Analyzed retry behavior across both EventBridge Scheduler and Lambda asynchronous invocations, implementing a Dead-Letter Queue (DLQ), failure destination, and DynamoDB conditional-write idempotency (`attribute_not_exists`) to prevent duplicate processing and improve fault recovery.
* Designed a **DynamoDB GSI** aligned with access patterns using `active_district` as the Partition Key and `user_id` as the Sort Key, leveraging a sparse index to query active subscribers by district efficiently.
* Optimized application logic by grouping subscribers per district and reusing fetched weather data, reducing Weather API calls from 25 down to 3 on a test dataset of 25 subscribers across 3 districts.
* Evaluated scalability limits of the single-Lambda pattern and outlined future scaling paths using Amazon SQS, parallel per-district processing, sharding, and Step Functions Distributed Map as workload grows.

### Evidence / Screenshots
![Blog 1 Proof](/images/3-BlogsPosted/blog-1.png)

### References
1. AWS Step Functions Pricing: <https://aws.amazon.com/step-functions/pricing/>
2. Amazon EventBridge Pricing: <https://aws.amazon.com/eventbridge/pricing/>
3. Distributed Map – ItemReader: <https://docs.aws.amazon.com/step-functions/latest/dg/input-output-itemreader.html>
4. Invoke a Lambda Function on a Schedule: <https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html>
5. EventBridge Scheduler – Managing Schedules: <https://docs.aws.amazon.com/scheduler/latest/UserGuide/managing-schedule.html>
6. Configuring a Schedule's Dead-Letter Queue: <https://docs.aws.amazon.com/scheduler/latest/UserGuide/configuring-schedule-dlq.html>
7. Amazon DynamoDB – USENIX ATC 2022: <https://www.usenix.org/conference/atc22/presentation/elhemali>
8. GSI Write Throttling and Back Pressure: <https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/gsi-throttling.html>
