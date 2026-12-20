---
title: "Cost Estimation and Optimization"
date: 2026-12-19
weight: 10
chapter: false
pre: " <b> 5.10. </b> "
---

### 5.10.1. Overview

AgriPulse uses a serverless architecture combined with event-driven processing. Instead of keeping servers running around the clock, processing components are triggered on a schedule, when data changes, or when users send requests.

Operational costs mainly come from:

* Collecting, storing, and updating coffee price and weather data.
* Analyzing data and generating briefings.
* Serving API requests and delivering the Dashboard frontend.
* Sending email notifications to subscribers.
* Storing logs, monitoring metrics, and sending operational alerts.

The goal is to support a pilot-scale workload, make good use of AWS Free Tier limits, and avoid paying for idle resources.

### 5.10.2. Cost Estimation Assumptions

The estimate is based on the system configuration and the [DAU_VAO_PRICING_CALCULATOR.csv](https://github.com/TrieuHieu842/AWS-AgriPulse/blob/integration/agripulse/notification/docs/DAU_VAO_PRICING_CALCULATOR.csv) reference file on the project's integration branch.

| Parameter | Value |
| --- | --- |
| AWS Region | Asia Pacific (Singapore) |
| Region Code | ap-southeast-1 |
| Environment | INT |
| Operating duration | 30 days/month |
| HTTP API requests | 50,000 requests/month |
| Outbound emails | 1,000 emails/month |
| Expected Lambda invocations | 65,750 invocations/month |
| Expected Lambda compute | 25,485 GB-seconds/month |
| Alert budget | 10 USD/month |

These figures are assumptions for estimation purposes, not actual usage numbers pulled from AWS Billing.

#### Scheduled Job Frequency

| Job | Frequency | Runs/month |
| --- | --- | --- |
| Current weather collection | Every 30 minutes | 1,440 |
| Weather forecast collection | Every 3 hours | 240 |
| Coffee price collection | 4 times/day | 120 |
| Historical data collection | Once/day | 30 |
| Data health check | Once/day | 30 |
| Periodic analytics tick | Every 15 minutes | 2,880 |
| Daily briefing generation | Once/day | 30 |
| Total | - | 4,770 |

The coffee price collection count assumes that the corresponding price collection flags are enabled.

### 5.10.3. AWS Lambda Usage Estimate

AWS Lambda costs depend on the number of invocations, allocated memory, and execution duration per run.

| Subsystem | Invocations/month | Assumed Memory | Average Duration | GB-seconds |
| --- | --- | --- | --- | --- |
| TV1 - Data Collection | 1,860 | 256 MB | 10 seconds | 4,650 |
| TV2 - Analytics | 12,390 | 512 MB | 3 seconds | 18,585 |
| TV3 - Web & API | 50,000 | 256 MB | 0.15 seconds | 1,875 |
| TV4 - Notification | 1,500 | 256 MB | 1 second | 375 |
| Total | 65,750 | - | - | 25,485 |

<!-- TODO: Add the expected Lambda resource usage breakdown chart here -->

Out of the 25,485 GB-seconds/month total, TV2 - Analytics accounts for the largest share (72.9%) because it handles both DynamoDB Streams events and periodic scheduled tasks.

Under AWS Lambda pricing, the monthly Free Tier includes 1 million requests and 400,000 GB-seconds. At this assumed load, AgriPulse can fit within the Free Tier if the account still has enough Free Tier allowance remaining.

### 5.10.4. Cost Breakdown by AWS Service

| AWS Service | Expected Monthly Usage | Pricing Basis |
| --- | --- | --- |
| Amazon EventBridge Scheduler | 4,770 invocations | Number of invocations |
| AWS Lambda | 65,750 invocations | Requests and GB-seconds |
| Amazon DynamoDB | To be measured | Reads, writes, and storage |
| DynamoDB Streams | To be measured | Billable stream read usage |
| Amazon SQS | To be measured | Requests and polling |
| Amazon API Gateway | 50,000 HTTP requests | Requests and data transfer |
| Amazon S3 | To be measured | Storage and requests |
| Amazon CloudFront | To be measured | Requests and data transfer |
| Amazon SES | 1,000 emails | Outbound emails and email data |
| Amazon CloudWatch | To be measured | Logs, metrics, and alarms |
| Amazon SNS | To be measured | Publish and delivery requests |
| AWS Budgets | 1 recommended budget | Budget type and features used |

#### Partial Cost Estimate for Services with Input Data

Using reference pricing for AWS Lambda x86 and HTTP API in Singapore, along with the Amazon SES Essentials tier assumption:

| Service | Estimated Monthly Cost |
| --- | --- |
| Lambda - Requests | $0.0132 |
| Lambda - Compute | $0.4248 |
| EventBridge Scheduler - Within Free Tier | $0.0000 |
| API Gateway - HTTP API Requests | $0.0625 |
| Amazon SES - 1,000 emails | $0.1600 |
| Partial subtotal | $0.6605 |

This partial estimate does not deduct Lambda or API Gateway Free Tier allowances. It also excludes DynamoDB, SQS, S3, CloudFront, CloudWatch, SNS, data transfer fees, surcharges, and taxes.

Therefore, 0.66 USD/month is not the complete operating cost of AgriPulse.

### 5.10.5. Estimate with AWS Pricing Calculator

AWS Pricing Calculator helps model and review expected costs before scaling the system further.

#### Step 1. Create an Estimate

1. Open [AWS Pricing Calculator](https://calculator.aws/).
2. Click Create estimate.
3. Create a resource group named AgriPulse-INT.
4. Choose the Asia Pacific (Singapore) Region for regional services.

#### Step 2. Add AWS Services

Add the services used in the AgriPulse architecture:

* AWS Lambda
* Amazon DynamoDB
* Amazon EventBridge
* Amazon SQS
* Amazon API Gateway
* Amazon S3
* Amazon CloudFront
* Amazon SES
* Amazon CloudWatch
* Amazon SNS

#### Step 3. Enter Usage Parameters

Use the values defined in Sections 5.10.2 and 5.10.3.

For services without upfront input numbers, collect actual metrics from Amazon CloudWatch, resource storage sizes, and AWS Cost Explorer before finalizing the estimate.

#### Step 4. Review the Results

After entering all parameters:

* Review the cost breakdown for each service.
* Identify which services make up the largest share of costs.
* Check the total estimated monthly cost.
* Export the estimate to keep as workshop evidence.

<!-- TODO: Add a screenshot of the AgriPulse cost estimate in AWS Pricing Calculator (Figure 5.53) here -->

### 5.10.6. Cost Optimization Strategies

#### 1. Optimize Compute Resources

* Use AWS Lambda instead of always-on servers.
* Tune Lambda memory settings based on actual execution time and resource usage.
* Trigger tasks only on schedules or data change events.
* Avoid duplicate processing using idempotency checks.

#### 2. Optimize Data Storage

* Use DynamoDB On-demand capacity for variable traffic patterns.
* Design Partition Keys and Sort Keys to match system query patterns.
* Use Query operations instead of full-table Scans whenever possible.
* Control data retention and use TTL for temporary records.

#### 3. Optimize Web and API Delivery

* Use Amazon S3 to store static Dashboard assets.
* Use Amazon CloudFront to cache and deliver static assets.
* Reduce unnecessary API requests.
* Match Dashboard refresh intervals to the source data update cycle.

#### 4. Optimize Notifications

* Only create and send notifications when events meet business rules.
* Prevent duplicate emails.
* Control retry limits and use Dead-letter Queues to handle failed messages.
* Monitor sent email volume and delivery errors.

#### 5. Optimize Operational Monitoring

* Set reasonable retention periods for CloudWatch Logs.
* Avoid logging unnecessary payloads.
* Create only the CloudWatch Alarms needed for real operational monitoring.
* Delete unused DEV resources after development and testing are complete.

### 5.10.7. Budget Control with AWS Budgets

AgriPulse uses a recommended budget of 10 USD/month to track AWS spending.

Alert thresholds are configured as follows:

| Alert Threshold | Spend Amount | Purpose |
| --- | --- | --- |
| 50% | $5 | Early warning |
| 80% | $8 | Budget warning |
| 100% | $10 | Budget reached |

These are budget threshold settings, not actual spending figures.

In the AWS Management Console:

1. Open Billing and Cost Management.
2. Select Budgets.
3. Click Create budget.
4. Create a monthly budget set to 10 USD.
5. Configure the alert thresholds.
6. Add the recipient email address for notifications.
7. Check the budget status after creation.

If the budget is already created through AWS SAM, do not create a duplicate budget in the Console.

AWS Budgets only tracks spending and sends alerts. Setting a budget does not automatically stop AWS services when the limit is reached.

![AWS Budgets overview showing account Free Tier budget ($200.00, $0.00 actual spend)](/images/5-Workshop/5.7-Monitoring/aws-budget-10usd.png "AWS Budgets account overview - Free Tier $200.00 budget at $0.00 actual spend (Figure 5.54)")

> Note: This screenshot shows the AWS account's default `$200.00` Free Tier/credit budget (`My-200$-budget`, `$0.00` actual spend). The project-level lab budget target configured in `notification/template.yaml` (conditional on `CreateAccountBudget=true`) is `$10/month`.

### 5.10.8. Summary

Using a serverless architecture helps AgriPulse avoid paying for idle infrastructure when no processing is needed. At pilot scale, expected compute usage stays relatively low compared to the AWS Lambda Free Tier.

Still, total operating cost depends on storage volume, database requests, log retention, Dashboard traffic, and the pricing rules applied to your AWS account.

Combining AWS Pricing Calculator, AWS Budgets, and AWS Cost Explorer lets the team estimate, monitor, and adjust costs proactively while operating the system.
