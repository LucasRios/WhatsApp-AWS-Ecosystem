# WhatsApp AWS Ecosystem

> Distributed WhatsApp messaging platform built on AWS Lambda and SQS — handles inbound message reception, credential management, multi-stage delivery pipelines, and persistent storage with full audit trail.

![Architecture](https://img.shields.io/badge/Architecture-Event--Driven-blue)
![AWS](https://img.shields.io/badge/AWS-Lambda%20%7C%20SQS%20%7C%20RDS-orange)
![Runtime](https://img.shields.io/badge/Runtime-.NET%208-purple)
![API](https://img.shields.io/badge/API-Meta%20WhatsApp%20Cloud-green)

---

## Overview

This ecosystem processes WhatsApp messages end-to-end using a fully serverless, event-driven architecture on AWS. Each stage of the pipeline is an independent Lambda function triggered by SQS queues, enabling horizontal scaling, fault isolation, and retry logic per stage.

The system was designed to handle high-volume messaging workloads where individual Lambda failures must not cascade — each function can fail, retry, and recover independently without affecting the rest of the pipeline.

---

## Architecture

```
Meta WhatsApp Cloud API
        │
        ▼
┌───────────────────┐
│  LambdaSQSReceiver │  ← Webhook receiver, validates payload, enqueues message
└────────┬──────────┘
         │ SQS (inbound queue)
         ▼
┌──────────────────────────────┐
│  LambdaGetMetaCredentials    │  ← Retrieves access tokens and phone number IDs
└────────┬─────────────────────┘
         │ SQS (credentials queue)
         ▼
┌───────────────────┐
│  LambdaSQSEnvio   │  ← Orchestrates outbound message delivery
└────────┬──────────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
┌──────────┐  ┌───────────────────────────┐
│ PostAPI  │  │  SalvaRetorno             │
│ Lambda   │  │  Lambda                   │
│          │  │                           │
│ Calls    │  │ Persists delivery result  │
│ Meta API │  │ to SQS → SQLWriter        │
└──────────┘  └──────────┬────────────────┘
                         │ SQS (persistence queue)
                         ▼
              ┌──────────────────┐
              │  LambdaSQLWriter │  ← Writes final state to SQL Server (RDS)
              └──────────────────┘
```

---

## Services & Components

### Lambda Functions (`src/`)

| Function | Responsibility |
|---|---|
| [LambdaGetMetaCredentials](src/LambdaGetMetaCredentials) | Fetches and rotates Meta API credentials from secure storage |
| [LambdaSQSReceiver](src/LambdaSQSReceiver) | Validates inbound webhooks from Meta and routes to the pipeline |
| [LambdaSQSEnvio](src/LambdaSQSEnvio) | Orchestration layer — coordinates message delivery across services |
| [LambdaSQSEnvioPostAPI](src/LambdaSQSEnvioPostAPI) | Executes HTTP calls to the Meta WhatsApp Cloud API |
| [LambdaSQSEnvioSalvaRetorno](src/LambdaSQSEnvioSalvaRetorno) | Captures API response and enqueues for persistence |
| [LambdaSQLWriter](src/LambdaSQLWriter) | Writes message status and audit trail to SQL Server |

### AWS Services

- **AWS Lambda** — stateless compute per pipeline stage
- **Amazon SQS** — decouples stages, enables per-stage retries and DLQ
- **Amazon RDS (SQL Server)** — persistent message storage and audit trail
- **AWS IAM** — least-privilege roles per Lambda function
- **AWS Secrets Manager** — secure storage for Meta API credentials

### External Integration

- **Meta WhatsApp Cloud API** — send/receive WhatsApp messages at scale

---

## Message Flow

1. Meta sends a webhook POST to the `LambdaSQSReceiver` endpoint
2. Receiver validates the signature, extracts the message payload, and enqueues it to SQS
3. `LambdaGetMetaCredentials` is triggered, retrieves a valid access token, and forwards to the delivery queue
4. `LambdaSQSEnvio` orchestrates delivery — splits into API call and persistence branches
5. `LambdaSQSEnvioPostAPI` calls the Meta Cloud API with the outbound message
6. `LambdaSQSEnvioSalvaRetorno` captures the API response and enqueues for writing
7. `LambdaSQLWriter` persists the final message state and delivery status to RDS

Each transition between stages is mediated by SQS, which provides:
- **At-least-once delivery** with configurable retry
- **Dead Letter Queues (DLQ)** for failed messages
- **Stage isolation** — a failure in PostAPI does not affect SQLWriter

---

## Repository Structure

```
WhatsApp-AWS-Ecosystem/
├── src/
│   ├── LambdaGetMetaCredentials/
│   ├── LambdaSQSReceiver/
│   ├── LambdaSQSEnvio/
│   ├── LambdaSQSEnvioPostAPI/
│   ├── LambdaSQSEnvioSalvaRetorno/
│   └── LambdaSQLWriter/
├── docs/
│   ├── Architecture/
│   ├── Diagrams/
│   └── SequenceDiagrams/
└── infrastructure/
    ├── aws/
    ├── iam/
    └── sqs/
```

Each Lambda under `src/` is a self-contained .NET 8 project with its own dependencies and deployment configuration, integrated here via `git subtree` to preserve individual commit histories.

---

## Getting Started

**Prerequisites:** .NET 8 SDK, AWS CLI configured, access to AWS Lambda + SQS + RDS.

Each Lambda under `src/` is a standalone .NET 8 project:

```bash
# Build and publish a single Lambda
cd src/LambdaSQSReceiver
dotnet publish -c Release -r linux-x64 --self-contained false

# Deploy via AWS CLI
aws lambda update-function-code \
  --function-name LambdaSQSReceiver \
  --zip-file fileb://publish.zip
```

### Required Environment Variables / Secrets

| Variable | Where | Description |
|---|---|---|
| `META_VERIFY_TOKEN` | Lambda env | Webhook verification token from Meta |
| `META_ACCESS_TOKEN` | Secrets Manager | Meta WhatsApp Cloud API access token |
| `META_PHONE_NUMBER_ID` | Secrets Manager | WhatsApp sender phone number ID |
| `DB_CONNECTION_STRING` | Secrets Manager | RDS SQL Server connection string |
| SQS queue URLs | Lambda env | One per stage — configured in `infrastructure/sqs/` |

---

## Design Decisions

**Why SQS between every stage?**
Each Lambda has a distinct failure domain. Using SQS as the transport between stages means a transient failure (network timeout, Meta API rate limit, DB connection error) triggers an automatic retry without losing the message or blocking other stages.

**Why separate credentials Lambda?**
Credential rotation and access token management are cross-cutting concerns. Isolating them in a dedicated function simplifies auditing and allows token refresh logic to evolve independently from delivery logic.

**Why SQL Server over DynamoDB?**
The business requirement was full relational audit trail with complex query support across message history, delivery status, and customer records — workloads where RDS SQL Server is a better fit than a key-value store.

---

## Tech Stack

- **.NET 8** (C#) — Lambda runtime
- **AWS Lambda** — serverless compute
- **Amazon SQS** — message queuing
- **Amazon RDS SQL Server** — relational persistence
- **Meta WhatsApp Cloud API** — messaging platform
- **AWS IAM / Secrets Manager** — security layer

---

## License

MIT
