# Message Flow — Sequence Diagram

```mermaid
sequenceDiagram
    actor User as WhatsApp User
    participant Meta as Meta Cloud API
    participant Receiver as LambdaSQSReceiver
    participant SQS1 as SQS (inbound)
    participant Creds as LambdaGetMetaCredentials
    participant SQS2 as SQS (delivery)
    participant Envio as LambdaSQSEnvio
    participant PostAPI as LambdaSQSEnvioPostAPI
    participant SQS3 as SQS (persistence)
    participant Retorno as LambdaSQSEnvioSalvaRetorno
    participant Writer as LambdaSQLWriter
    participant DB as RDS SQL Server

    User->>Meta: Send WhatsApp message
    Meta->>Receiver: POST /webhook (signed payload)
    Receiver->>Receiver: Validate signature
    Receiver->>SQS1: Enqueue message event
    Receiver-->>Meta: HTTP 200 OK

    SQS1->>Creds: Trigger (batch)
    Creds->>Creds: Retrieve token from Secrets Manager
    Creds->>SQS2: Enqueue with credentials attached

    SQS2->>Envio: Trigger (batch)
    Envio->>PostAPI: Forward to API queue
    Envio->>Retorno: Forward to persistence queue

    PostAPI->>Meta: POST /messages (WhatsApp Cloud API)
    Meta-->>PostAPI: Response (message_id, status)
    PostAPI->>SQS3: Enqueue delivery result

    SQS3->>Retorno: Trigger
    Retorno->>Writer: Enqueue for SQL write

    Writer->>DB: INSERT message status + audit trail
    DB-->>Writer: Confirm write
```

## Notes

- `LambdaSQSReceiver` must respond to Meta within **5 seconds** or the webhook is retried
- All SQS queues have a configured **Dead Letter Queue (DLQ)** for unprocessable messages
- `LambdaGetMetaCredentials` caches tokens to avoid redundant Secrets Manager calls
- `LambdaSQSEnvio` fans out to PostAPI and Retorno independently — persistence does not block delivery
