# Registro de decisões

Formato: MADR, com metadados (status, datas, decisores, consultados), contexto, drivers, opções consideradas, decisão, consequências positivas e negativas, prós e contras por opção, confirmação e fontes. Alternativas que não foram discutidas na reunião aparecem marcadas como "plausível, não discutida".

| ADR | Decisão | Status | Decisores |
|---|---|---|---|
| [ADR-001](ADR-001-outbox-no-mysql.md) | Registrar o evento na transação do pedido (outbox no MySQL) | Aceita | Larissa, Diego, Bruno |
| [ADR-002](ADR-002-retentativas-e-dlq.md) | Limitar retentativas com backoff exponencial e preservar a falha terminal em DLQ | Aceita | Larissa, Diego |
| [ADR-003](ADR-003-assinatura-por-endpoint.md) | Assinar o corpo com HMAC-SHA256 e um segredo por endpoint, com rotação em 24 h | Aceita | Sofia, Larissa |
| [ADR-004](ADR-004-entrega-e-deduplicacao.md) | Entrega at-least-once com deduplicação pelo X-Event-Id | Aceita | Larissa, Diego |
| [ADR-005](ADR-005-worker-separado.md) | Worker em processo separado, com polling de 2 segundos | Aceita | Larissa, Diego |
| [ADR-006](ADR-006-padroes-do-oms.md) | Reusar os padrões existentes do OMS no módulo de webhooks | Aceita | Larissa, Bruno |

```mermaid
flowchart LR
    A1[ADR-001 Outbox no MySQL] --> A5[ADR-005 Worker separado]
    A1 --> A2[ADR-002 Retry e DLQ]
    A2 --> A4[ADR-004 At-least-once]
    A3[ADR-003 HMAC por endpoint] --> A4
    A6[ADR-006 Padrões do OMS] --> A1
    A6 --> A3
    A6 --> A5
```
