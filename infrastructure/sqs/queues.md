# SQS Queue Configuration

| Queue Name | Trigger | Consumer | Visibility Timeout | Max Receive Count | DLQ |
|---|---|---|---|---|---|
| `whatsapp-inbound-queue` | Meta webhook | LambdaGetMetaCredentials | 30s | 3 | `whatsapp-inbound-dlq` |
| `whatsapp-delivery-queue` | LambdaGetMetaCredentials | LambdaSQSEnvio | 60s | 3 | `whatsapp-delivery-dlq` |
| `whatsapp-postapi-queue` | LambdaSQSEnvio | LambdaSQSEnvioPostAPI | 60s | 5 | `whatsapp-postapi-dlq` |
| `whatsapp-persistence-queue` | LambdaSQSEnvio | LambdaSQSEnvioSalvaRetorno | 30s | 3 | `whatsapp-persistence-dlq` |
| `whatsapp-sqlwriter-queue` | LambdaSQSEnvioSalvaRetorno | LambdaSQLWriter | 30s | 3 | `whatsapp-sqlwriter-dlq` |

## Retry Strategy

- **Max Receive Count**: number of delivery attempts before message is sent to DLQ
- **PostAPI queue** allows 5 retries due to Meta API transient rate limits
- All DLQs are monitored via CloudWatch alarms — a message in DLQ requires manual investigation

## Batch Size

All Lambda triggers are configured with `batchSize: 1` by default to ensure:
- Simple error attribution per message
- No partial batch failure complexity

Can be increased to `batchSize: 10` on high-volume queues (inbound, sqlwriter) after load testing.
