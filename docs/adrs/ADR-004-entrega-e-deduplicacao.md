# ADR-004 · Entrega at-least-once com deduplicação pelo X-Event-Id

| Campo | Valor |
|---|---|
| Status | Aceita (decidida na reunião técnica; implementação futura) |
| Data da decisão | Reunião técnica de quinta-feira, [09:26] (a transcrição não registra o dia do mês) |
| Data do registro | 19/12/2026, revisado em 21/12/2026 |
| Decisores | Larissa (Tech Lead), Diego (Plataforma) |
| Consultados | Bruno (Pedidos), Sofia (Segurança), Marcos (Produto) |
| Relacionadas | [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-002](ADR-002-retentativas-e-dlq.md), [ADR-003](ADR-003-assinatura-por-endpoint.md) |

## Contexto e problema

Com retentativas ([ADR-002](ADR-002-retentativas-e-dlq.md)), o worker pode enviar um evento, o cliente processá-lo e a resposta se perder (timeout de 10 s, queda de rede, queda do worker antes de marcar como entregue). O emissor não tem como observar o commit do consumidor. É preciso escolher a garantia de entrega e como o cliente reconhece repetições.

## Drivers da decisão

- Não perder eventos (consequência de [ADR-001](ADR-001-outbox-no-mysql.md)).
- Complexidade compatível com um time pequeno ([09:07] Diego).
- Seguir o padrão de mercado que os clientes já conhecem ([09:25] Diego).

## Opções consideradas

1. **Exactly-once** com coordenação entre OMS e cliente ([09:25] Diego, descartada).
2. **At-most-once**: enviar uma vez e nunca repetir. Opção plausível, não discutida; incompatível com a decisão de retentar do [ADR-002](ADR-002-retentativas-e-dlq.md).
3. **At-least-once com identificador estável** no header `X-Event-Id` ([09:24] e [09:25] Diego).

## Decisão

**Opção 3.** "At-least-once com X-Event-Id pra dedup do lado do cliente" ([09:26] Larissa). O UUID é gerado quando o evento entra na outbox ([09:25] Diego), é o mesmo em todas as retentativas e no replay, e o cliente deduplica pelo `event_id` do lado dele. O produto documenta essa responsabilidade com destaque no portal do desenvolvedor ([09:26] Marcos). A chave primária da outbox também é UUID, seguindo o padrão do projeto ([09:51] Larissa; ver `@default(uuid())` em [schema.prisma](../../prisma/schema.prisma)).

## Consequências

**Positivas**

- Nenhum evento é perdido silenciosamente: na dúvida, o worker reenvia.
- Implementação simples no OMS; mesmo modelo usado por Stripe e GitHub, citado na reunião ([09:25] Diego).
- O `X-Event-Id` também serve para correlacionar logs e histórico de entregas (uso proposto no FDD).

**Negativas (trade-offs aceitos)**

- Joga responsabilidade de deduplicação para o cliente ([09:25] Sofia); integradores descuidados podem aplicar o efeito duas vezes.
- O cliente precisa guardar os IDs processados por algum tempo; o OMS não define esse prazo.
- O suporte passa a explicar duplicatas legítimas; mitigado pela documentação do portal ([09:26] Marcos).

## Prós e contras das opções

| Opção | Prós | Contras |
|---|---|---|
| 1. Exactly-once | Cliente não trata duplicata | Exige coordenação dos dois lados, "fica muito mais complexo" ([09:25] Diego) |
| 2. At-most-once | Nunca duplica | Perde eventos em qualquer falha; contradiz a política de retry |
| 3. At-least-once + `X-Event-Id` (escolhida) | Simples, padrão de mercado, sem perda | Duplicatas possíveis; deduplicação no cliente |

## Confirmação

- Teste que simula perda de confirmação (receptor processa e não responde dentro de 10 s): as duas chamadas têm o mesmo `X-Event-Id` e o mesmo corpo (FDD, CAT-04).
- Teste de replay: o evento reenviado a partir da DLQ mantém o `event_id` original.

## Mais informações

- Fontes: [09:24] Diego, [09:25] Diego, [09:25] Sofia, [09:26] Marcos, [09:26] Larissa, [09:51] Larissa.
- Rastreabilidade: [TRACKER](../TRACKER.md).
