---
title: "Event 1"
date: 2026-11-14
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Event 1: Cloud Mastery – Building and Operating AI Agents

| Item | Details |
| --- | --- |
| Event Name | Cloud Mastery – Building and Operating AI Agents |
| Speakers | First Cloud Journey (FCJ) community members |
| Date | Saturday, 14/11/2026 |
| Time | 09:00 – 12:00 (UTC+7) |
| Location | 26th Floor, Bitexco Financial Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City |
| Format | In-person technical sharing |
| Role | Attendee |

### Event Overview

The sharing session focused on what is required to take an AI agent from a prototype to production safely and reliably, covering four core areas (security, scalability, reliability, and cost control), the five components of Amazon Bedrock AgentCore, access control at the gateway and backend layers, context/memory separation, and observability/tracing.

### Main Content Covered

1. Session 1: Moving AI Agents from Prototype to Production

The opening session used practical application examples to explain why a working demo is not ready for production users. Moving to real operations requires addressing four key areas: security, scalability, reliability, and cost control. In practice, backend systems surrounding an agent still need explicit timeouts, concurrency/rate limits, step limits, and tool permissions rather than leaving execution unbounded.

2. Session 2: Core Components of Amazon Bedrock AgentCore

The second part introduced how an AI agent selects tools, calls APIs, and processes results, and broke down the five infrastructure components of Amazon Bedrock AgentCore:

* AgentCore Runtime: Serverless execution environment providing per-session isolation on microVMs, support for long-running tasks, and auto-scaling.
* AgentCore Identity: Manages user/agent identity verification, JWT/OAuth credentials, and least-privilege delegation when invoking downstream tools.
* AgentCore Gateway: Exposes existing APIs, AWS Lambda functions, OpenAPI/Smithy specs, or MCP servers as standardized tools for agents with centralized access control and routing.
* AgentCore Memory: Separates short-term in-session conversation state from long-term memory (facts, preferences, summaries across sessions) so developers do not have to manage a separate memory store from scratch.
* AgentCore Observability: Captures traces, logs, and metrics at each step of an agent run (model inference time, tool invocations, data queries, token usage, and errors), integrating with OpenTelemetry, Amazon CloudWatch, and AWS X-Ray.

3. Session 3: Access Control, Context Management, and Tracing / Evaluation

The final session focused on operational control across three areas:

* Authorization at Gateway and Backend: Gateway authentication (JWT/OAuth) and AgentCore Identity restrict which tools an agent can call, while data-level authorization must still be enforced by the backend so users only access their own permitted records. Content guardrails and access control solve two separate problems and should not replace one another.
* Context and Memory Separation: Conversation memory helps resolve follow-up context across turns, whereas current business state (such as live inventory or up-to-date records) must always be queried from live data sources. Pruning unnecessary history helps reduce latency, prompt noise, and token cost.
* Tracing and Evaluation: Distributed traces separate latency across model reasoning, database queries, and external API calls to locate bottlenecks quickly. Quality, latency, and token cost should also be measured consistently against a fixed evaluation question set.

### Lessons Learned & Application

* Separate operational infrastructure (runtime, gateway, identity, memory, observability) from core application logic instead of tightly coupling everything inside a single script.
* Enforce security and permissions at the IAM, gateway, and backend data layers rather than relying on prompt instructions or output filters.
* Keep conversational/cached context separate from live operational data, and trim redundant payloads to keep latency and cost predictable.
* Use structured logs, metrics, and step-by-step traces (CloudWatch, OpenTelemetry, X-Ray) to isolate timeouts, failed external calls, and data errors quickly.
* Application to personal work: Based on the knowledge shared at the event, Amazon Bedrock can be applied to add an assistant feature to the project to help answer user questions about information if time permits.

### Check-in Photos

![Event 1 Check-in](/images/events/event-1.jpg)

### References

1. Amazon Bedrock AgentCore Overview: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html>
2. Amazon Bedrock AgentCore Runtime: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html>
3. Amazon Bedrock AgentCore Identity: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity.html>
4. Amazon Bedrock AgentCore Gateway: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html>
5. Amazon Bedrock AgentCore Memory: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html>
6. Amazon Bedrock AgentCore Observability: <https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html>
