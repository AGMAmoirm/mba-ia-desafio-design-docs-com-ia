# ADR-005 · Worker em processo separado, com polling de 2 segundos

| Campo | Valor |
|---|---|
| Status | Aceita (decidida na reunião técnica; implementação futura) |
| Data da decisão | Reunião técnica de quinta-feira, [09:10] e [09:11] (a transcrição não registra o dia do mês) |
| Data do registro | 19/12/2026, revisado em 21/12/2026 |
| Decisores | Larissa (Tech Lead), Diego (Plataforma) |
| Consultados | Bruno (Pedidos), Marcos (Produto) |
| Relacionadas | [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-002](ADR-002-retentativas-e-dlq.md), [ADR-006](ADR-006-padroes-do-oms.md) |

## Contexto e problema

Com a outbox no MySQL ([ADR-001](ADR-001-outbox-no-mysql.md)), alguém precisa ler os eventos pendentes e fazer as chamadas HTTP. Hoje o projeto tem uma única entry-point, [src/server.ts](../../src/server.ts), que sobe a API Express. É preciso decidir como o consumidor descobre eventos novos e em que processo ele roda.

## Drivers da decisão

- Latência abaixo de 10 s ([09:02] Marcos).
- Reinício da API não pode derrubar a entrega ([09:11] Diego).
- Sem infraestrutura nova; mesma stack e mesmo banco ([09:11] Diego, [09:11] Bruno).
- MySQL não tem `LISTEN/NOTIFY` como o Postgres ([09:09] Diego).

## Opções consideradas

**Descoberta de eventos**

1. Trigger no MySQL para tornar o worker reativo ([09:09] Bruno).
2. Polling em loop a cada 2 s ([09:09] Diego).

**Onde roda**

A. Loop dentro do processo da API (implícito na objeção de [09:11] Diego).
B. Processo Node separado, com entry-point própria `src/worker.ts` e script `npm run worker` ([09:11] Larissa).

## Decisão

**Opções 2 e B.** "Worker em polling, 2s. A latência mínima vai ser 2 segundos no pior caso. Aceitamos" ([09:10] Larissa). O worker roda como processo separado ([09:11] Diego), em `src/worker.ts`, ao lado de `src/server.ts` ([09:11] Larissa, [09:28] Bruno), com a lógica de processamento em `src/modules/webhooks/webhook.processor.ts` ([09:28] Bruno). Usa o mesmo banco e a mesma `DATABASE_URL`, com uma instância própria de `PrismaClient` ([09:30] Bruno), criada pela função `createPrismaClient` já existente em [config/database.ts](../../src/config/database.ts). Roda como instância única nesta fase ([09:12] Diego).

## Consequências

**Positivas**

- Deploys e reinícios da API não interrompem entregas em andamento.
- Latência de descoberta limitada ao intervalo de polling (2 s), dentro do orçamento de 10 s.
- Mesma linguagem, logger e acesso a dados; nenhum componente novo de infraestrutura.

**Negativas (trade-offs aceitos)**

- Consultas a cada 2 s mesmo sem tráfego.
- Um único worker limita a vazão; um receptor que estoura o timeout de 10 s atrasa os demais eventos do lote.
- A ordem por pedido só vale com um worker; escalar exige particionar por `order_id` ou lock pessimista, "problema do futuro" ([09:13] Diego). Registrado como limitação conhecida ([09:13] Larissa).
- Mais um processo para operar e monitorar; se ele parar, eventos acumulam (métrica de idade da pendência mais antiga no FDD).

## Prós e contras das opções

| Opção | Prós | Contras |
|---|---|---|
| 1. Trigger MySQL | Reativo, sem polling vazio | Trigger "só executa SQL", não notifica processo externo; exigiria improviso (arquivo, endpoint) ([09:09] Diego) |
| 2. Polling 2 s (escolhida) | Simples, previsível, atende < 10 s | Consultas ociosas; 2 s de latência no pior caso |
| A. Loop na API | Um processo a menos | "Se a API reinicia, perde o worker" ([09:11] Diego) |
| B. Processo separado (escolhida) | Ciclo de vida independente | Novo processo para operar; `PrismaClient` próprio |

## Confirmação

- `npm run worker` sobe o processo sem iniciar o servidor HTTP; derrubar a API não interrompe o loop.
- Teste de latência no ensaio de aceite: p95 entre o commit da transição e a recepção abaixo de 10 s (PRD, OBJ01).

## Mais informações

- Fontes: [09:02] Marcos, [09:09] Diego, [09:09] Bruno, [09:10] Larissa, [09:11] Diego, [09:11] Larissa, [09:11] Bruno, [09:12] Diego, [09:13] Diego, [09:13] Larissa, [09:28] Bruno, [09:30] Bruno.
- Estrutura de arquivos e ciclo do worker: [FDD](../FDD.md).
- Rastreabilidade: [TRACKER](../TRACKER.md).
