# ADR-001 · Registrar o evento na transação do pedido (outbox no MySQL)

| Campo | Valor |
|---|---|
| Status | Aceita (decidida na reunião técnica; implementação futura) |
| Data da decisão | Reunião técnica de quinta-feira, [09:08] (a transcrição não registra o dia do mês) |
| Data do registro | 19/12/2026, revisado em 21/12/2026 |
| Decisores | Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos) |
| Consultados | Marcos (Produto), Sofia (Segurança) |
| Relacionadas | [ADR-002](ADR-002-retentativas-e-dlq.md), [ADR-004](ADR-004-entrega-e-deduplicacao.md), [ADR-005](ADR-005-worker-separado.md), [ADR-006](ADR-006-padroes-do-oms.md) |

## Contexto e problema

Três clientes B2B querem ser avisados quando o status dos seus pedidos muda ([09:00] Marcos). A mudança de status acontece em `OrderService.changeStatus` ([order.service.ts](../../src/modules/orders/order.service.ts)), dentro de `prisma.$transaction`, que já atualiza `orders`, insere em `order_status_history` e debita ou repõe `stock_quantity` conforme [order.status.ts](../../src/modules/orders/order.status.ts) ([09:04] Bruno). A pergunta é: onde e quando registrar a intenção de notificar sem acoplar a transação a um sistema externo e sem perder eventos?

## Drivers da decisão

- **Consistência:** se o status mudou, o evento precisa existir; se houve rollback, o evento não pode existir ([09:06] Diego, [09:40] Bruno).
- **Isolamento de falhas:** um cliente lento ou fora do ar não pode travar mudanças de status de outros pedidos ([09:04] Bruno).
- **Time pequeno:** evitar nova infraestrutura para operar ([09:07] Diego).
- **Latência aceitável:** abaixo de 10 s é "tempo real" para os clientes ([09:02] Marcos).

## Opções consideradas

1. Chamada HTTP síncrona dentro de `changeStatus`.
2. Redis Streams (ou fila dedicada equivalente).
3. Tabela `webhook_outbox` no MySQL existente, gravada na mesma transação (padrão outbox).

## Decisão

**Opção 3.** Dentro da mesma transação de `changeStatus`, depois de gravar pedido e histórico, inserir uma linha por endpoint inscrito em `webhook_outbox`, com o payload já renderizado (snapshot) e um UUID próprio. A inserção usa o `tx` recebido por `publishWebhookEvent(tx, order, fromStatus, toStatus)` ([09:41] Bruno). Falha ao gravar a outbox faz rollback de toda a mudança ([09:40] Bruno). Registrado como decisão por Larissa em [09:08].

## Consequências

**Positivas**

- Commit do pedido e registro do evento são atômicos: não existe status alterado sem evento nem evento de transação desfeita.
- A resposta do `PATCH /orders/:id/status` deixa de depender do receptor externo.
- Nenhuma infraestrutura nova: mesmo MySQL, mesma `DATABASE_URL` ([config/database.ts](../../src/config/database.ts)).

**Negativas (trade-offs aceitos)**

- O MySQL passa a receber escritas extras na transação do pedido e leituras periódicas do worker; a tabela cresce e precisa de índices por estado e `created_at` ([09:08] Diego).
- A indisponibilidade do banco passa a bloquear mudanças de status com assinantes (antes já bloqueava; agora há uma escrita a mais).
- O arquivamento de linhas entregues (sugestão de ~30 dias) fica fora desta fase ([09:08] Diego): a tabela cresce até essa política existir.
- A entrega deixa de ser imediata: depende do polling do worker ([ADR-005](ADR-005-worker-separado.md)).

## Prós e contras das opções

### 1. HTTP síncrono na transação

- Bom: resposta imediata do receptor, sem componente novo.
- Ruim: prende a transação (e os locks de `orders`/`products`) durante a chamada externa; cliente lento trava outros pedidos ([09:04] Bruno).
- Ruim: se o cliente está fora do ar, não há resposta correta — dar rollback na mudança de status é inaceitável ([09:04] Bruno).
- Descartada: "Síncrono está fora de questão" ([09:06] Diego).

### 2. Redis Streams

- Bom: fila dedicada, consumidores nativos, menor carga no MySQL.
- Ruim: nova infraestrutura para subir e operar; "Redis Cluster pra isso é overengineering" ([09:07] Diego, [09:07] Larissa).
- Ruim: gravar no MySQL e publicar no Redis são duas escritas sem transação comum, o que reabre a janela de inconsistência que a outbox elimina.

### 3. Outbox no MySQL (escolhida)

- Bom: atomicidade garantida pelo banco já existente.
- Bom: reaproveita Prisma, transação e padrões atuais.
- Ruim: polling e crescimento de tabela, mitigados por índices e lote pequeno ([09:08] Diego).

## Confirmação

- Teste de integração que força erro na inserção da outbox e verifica que `orders`, `order_status_history` e estoque permanecem no estado anterior (FDD, critério CAT-02).
- Revisão de código: toda escrita em `webhook_outbox` usa o `tx` recebido, nunca o `PrismaClient` global.

## Mais informações

- Fontes na transcrição: [09:03] Larissa, [09:04] Bruno, [09:06] Diego, [09:07] Diego, [09:08] Diego, [09:08] Larissa, [09:40] Bruno, [09:41] Bruno, [09:52] Larissa.
- Detalhe do modelo de dados e do fluxo: [FDD](../FDD.md), seções "Modelo de dados" e "Fluxos detalhados".
- Rastreabilidade: [TRACKER](../TRACKER.md).
