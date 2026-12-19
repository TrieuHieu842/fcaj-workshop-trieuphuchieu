---
title: "Event 2"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Event 2: Cloud Mastery x FCAJ – CloudOps in Practice

| Item | Details |
| --- | --- |
| Event Name | Cloud Mastery x FCAJ – CloudOps in Practice |
| Organizers | FPT University and First Cloud AI Journey (FCAJ) |
| Speakers | Duy Khanh, Phuc Khang, Le Tan Luc, Nguyen Van Duy Khiem, Do Hoang Hieu |
| Date | Saturday, 12/12/2026 |
| Time | 9:00 - 12:00 |
| Location | 26th Floor, Bitexco Financial Tower, Ho Chi Minh City |
| Format | In-person workshop |
| Role | Attendee |

### Event Overview

The CloudOps workshop under the Cloud Mastery series was co-organized by FPT University and First Cloud AI Journey (FCAJ) at Bitexco Financial Tower. With nearly 200 students in attendance, the workshop walked through four practical enterprise cloud operations sessions and concluded with an interactive review quiz developed by the FCAJ team.

### Main Content Covered

1. Session 1: From Secure Code to Safe Release - Duy Khanh

The opening session framed CloudOps around securing and controlling the entire delivery pipeline rather than checking safety only at the end:

* Secure Code (Shift-Left Security): Integrating vulnerability scanning tools such as Snyk directly during coding so security issues are caught early before reaching shared environments.
* Build Safety, Deploy Safety, and Release Safety: Separating safety gates across build verification, zero-downtime deployment (Rolling, Blue/Green, Canary), and controlled release exposure using Feature Flags so faulty changes can be rolled back rapidly.

![Session 1 - From Secure Code to Safe Release](/images/events/event-2-ss1.jpg "Session 1: From Secure Code to Safe Release")

2. Session 2: Beyond Traditional CloudOps on AWS (Build - Break - Heal) - Phuc Khang

Addressing operational bottlenecks when CloudOps teams are overloaded with manual requests, the speaker presented how to move beyond traditional manual operations through three stages:

* Build: Standardizing self-service developer platforms (such as Backstage) and provisioning ephemeral environments automatically per Pull Request.
* Break: Running controlled Chaos Engineering experiments with AWS Fault Injection Service (AWS FIS) to expose system weaknesses proactively.
* Heal: Building closed-loop automated recovery workflows toward Agentic Ops to reduce manual intervention during incidents.

3. Session 3: VPC Peering & Transit Gateway: Connecting the Sky - Le Tan Luc & Nguyen Van Duy Khiem

Using strict multi-account isolation in banking as a practical scenario, the two speakers divided multi-VPC networking into clear stages:

* VPC Setup, Inter-VPC Communication, and VPC Peering (Le Tan Luc): How to design and deploy dedicated VPCs per workload/environment, enable controlled communication across VPCs, and use VPC Peering for direct point-to-point connections at small scale.
* AWS Transit Gateway and Hub-and-Spoke Architecture (Nguyen Van Duy Khiem): Why point-to-point peering becomes hard to manage as account and VPC counts grow, and how AWS Transit Gateway acts as a central hub combined with an Inspection VPC and Hybrid Cloud connectivity (VPN / Direct Connect) to balance security and cost.

![Session 3 - VPC Peering & Transit Gateway](/images/events/event-2-ss3.jpg "Session 3: VPC Peering & Transit Gateway: Connecting the Sky")

4. Session 4: Collapse or Survive: When an Availability Zone Fails - Do Hoang Hieu

The final session analyzed why systems designed as Multi-AZ on paper can still go down during real incidents:

* Gray Failures and Recovery Metrics: Identifying partial or degraded failures (Gray Failures) instead of assuming binary up/down states, and aligning system design with explicit RTO, RPO, and SLO targets.
* Static Stability and Traffic Shifting: Keeping backup capacity pre-provisioned rather than depending on live auto-scaling during an outage, and using Amazon Application Recovery Controller (ARC) Zonal Shift to move traffic away from an impaired Availability Zone.

5. Interactive Review Activity

At the end of the workshop, we joined a live boss-battle quiz game built by the FCAJ team to review the concepts covered across the four sessions.

### Lessons Learned & Application

* Delivery safety needs to be enforced across every stage—from secure coding and build checks to controlled deployment and feature-flag release—instead of relying on manual post-release fixes.
* Moving beyond traditional CloudOps requires proactive fault testing (Build - Break - Heal) and automated recovery rather than reactive firefighting.
* Multi-VPC networking choices depend on scale: VPC Peering fits direct low-count connections, whereas AWS Transit Gateway with an Inspection VPC suits growing multi-account environments.
* Multi-AZ resilience depends on handling Gray Failures, maintaining Static Stability, and having fast zonal isolation paths such as ARC Zonal Shift.
* Application to personal work: These practices are applied directly to reviewing IAM least-privilege policies and input data before deployment, separating DEV stacks with fixtures from INT, actively testing failure scenarios (API timeouts, retries, DLQs, and stale data), and setting CloudWatch Alarms with clear reliability thresholds.

### Check-in & Event Photos

Check-in photo at Bitexco Event Hall (12/12/2026):

![Event 2 Check-in](/images/events/event-2.jpg#checkin "Check-in at Cloud Mastery x FCAJ CloudOps Workshop")

Commemorative group photo with speakers, organizers, and attendees:

![Event 2 Group Photo](/images/events/event-2-review.jpg "Commemorative group photo at the end of the workshop")

### References

1. AWS Fault Injection Service User Guide: <https://docs.aws.amazon.com/fis/latest/userguide/what-is.html>
2. Amazon VPC Peering Guide: <https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html>
3. AWS Transit Gateway Guide: <https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html>
4. Amazon ARC Zonal Shift Documentation: <https://docs.aws.amazon.com/r53recovery/latest/dg/arc-zonal-shift.html>
