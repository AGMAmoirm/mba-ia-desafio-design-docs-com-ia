# ADR-002 · Limitar retentativas com backoff exponencial e preservar a falha terminal em DLQ

| Campo | Valor |
|---|---|
| Status | Aceita (decidida na reunião técnica; implementação futura) |
| Data da decisão | Reunião técnica de quinta-feira, [09:17] e [09:18] (a transcrição não registra o dia do mês) |
| Data do registro | 19/12/2026, revisado em 21/12/2026 |
| Decisores | Larissa (Tech Lead), Diego (Plataforma) |
| Consultados | Bruno (Pedidos), Marcos (Produto), Sofia (Segurança, para o replay) |
| Relacionadas | [ADR-001](ADR-001-outbox-no-mysql.md), [ADR-004](ADR-004-entrega-e-deduplicacao.md), [ADR-005](ADR-005-worker-separado.md) |

## Contexto e problema

O endpoint do cliente pode estar fora do ar. Já houve cliente com indisponibilidade de duas horas em manutenção planejada ([09:16] Diego). Também existem destinos que podem nunca voltar ([09:15] Diego). O worker precisa saber quantas vezes tentar, com que espaçamento e o que fazer quando desistir, sem perder a evidência da falha.

## Drivers da decisão

- Cobrir indisponibilidades de horas, não só de minutos ([09:16] Diego).
- Não deixar evento pendurado para sempre ([09:15] Diego).
- Manter a outbox principal enxuta para leitura do worker ([09:18] Diego).
- Permitir investigação e reprocessamento manual ([09:18] Bruno, [09:18] Diego).

## Opções consideradas

**Política de retentativa**

1. Três tentativas ([09:16] Bruno).
2. Retentativa indefinida com backoff ([09:15] Diego, citando quem defende).
3. Cinco tentativas com backoff exponencial 1 min, 5 min, 30 min, 2 h, 12 h ([09:15] e [09:17] Diego).

**Destino da falha terminal**

A. Marcar como `failed` na própria outbox ([09:17] Larissa, como pergunta).
B. Tabela separada `webhook_dead_letter` com payload, motivo e timestamp ([09:18] Diego).

## Decisão

**Opções 3 e B.** "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h" ([09:17] Larissa), repetido no resumo ([09:48] Larissa). Ao esgotar, o evento é movido para `webhook_dead_letter` com payload, motivo e timestamp ([09:18] Diego). Um ADMIN pode recolocá-lo como pendente via `POST /admin/webhooks/dead-letter/:id/replay` ([09:18] Diego, [09:36] Sofia), com o ator registrado para auditoria ([09:36] Sofia).

**Premissa de contagem adotada.** A reunião fala em "5 tentativas" e lista cinco intervalos. Diego descreve o total como "quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego). A soma dos cinco intervalos é 14 h 36 min, o que só fecha se houver uma espera antes de cada uma das cinco tentativas. Este pacote adota: **"5 tentativas" = 5 retentativas após a chamada inicial, totalizando até 6 chamadas HTTP**. A interpretação alternativa (5 chamadas no total) deixaria o intervalo de 12 h sem uso e encerraria em 2 h 36 min, o que contradiz o "quase 15 horas". A premissa está detalhada no [FDD](../FDD.md#premissas) e deve ser confirmada na sessão de revisão do design prevista em [09:50] Larissa.

## Consequências

**Positivas**

- Janela de ~15 h cobre manutenções planejadas longas ([09:16] Diego); falha permanente sai do fluxo normal.
- A outbox principal fica só com o que ainda pode ser entregue; a DLQ vira evidência para debug e reprocessamento ([09:18] Diego).
- O replay é auditável e restrito a ADMIN, reaproveitando `requireRole` de [auth.middleware.ts](../../src/middlewares/auth.middleware.ts) ([09:36] Larissa).

**Negativas (trade-offs aceitos)**

- Um cliente que volta depois de ~15 h perde eventos até alguém fazer replay manual; não há aviso automático por e-mail nesta fase ([09:37] Larissa).
- A DLQ vira uma fila operacional manual: alguém precisa monitorá-la (métrica de volume em DLQ no FDD).
- Retentativas podem repetir uma entrega que o cliente já processou: exige deduplicação no cliente ([ADR-004](ADR-004-entrega-e-deduplicacao.md)).
- Com um único worker e ordem por `created_at`, um evento antigo em espera não bloqueia por si só os seguintes do mesmo pedido; a ordem por pedido pode ser violada durante retentativas. Registrado como questão em aberto no RFC.

## Prós e contras das opções

| Opção | Prós | Contras |
|---|---|---|
| 1. Três tentativas | Desiste rápido, DLQ mais cedo | "Retentaria três vezes em 30 minutos e mataria" um cliente em manutenção de 2 h ([09:16] Diego) |
| 2. Indefinida | Nunca desiste | Evento pendurado para sempre se o cliente sumiu ([09:15] Diego) |
| 3. Cinco com 1m/5m/30m/2h/12h (escolhida) | Cobre ~15 h; teto claro | Espera longa antes da DLQ; cliente que cai mais de 15 h depende de replay, considerado aceitável ([09:17] Marcos) |
| A. `failed` na outbox | Uma tabela só | Mistura investigação com fila de entrega; leitura do worker fica mais pesada ([09:18] Diego) |
| B. Tabela DLQ (escolhida) | Leitura limpa da outbox; evidência isolada | Mais uma tabela e um fluxo de replay |

## Confirmação

- Teste com relógio controlado avançando pelos cinco intervalos: verificar 6 chamadas ao receptor de teste, `next_attempt_at` correto a cada falha e movimentação atômica para a DLQ após a última (FDD, CAT-05).
- Teste de replay: OPERATOR recebe 403; ADMIN recoloca o evento com o mesmo `event_id` e o log registra o usuário.

## Mais informações

- Fontes: [09:14] Larissa, [09:15] Diego, [09:16] Bruno, [09:16] Diego, [09:17] Diego, [09:17] Marcos, [09:17] Larissa, [09:18] Diego, [09:36] Sofia, [09:48] Larissa.
- Rastreabilidade: [TRACKER](../TRACKER.md).
