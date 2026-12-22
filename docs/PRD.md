# PRD · Webhooks de notificação de mudança de status de pedidos

| Metadado | Valor |
|---|---|
| Produto | OMS (Order Management System) |
| Responsável de produto | Marcos (PM) |
| Origem | Reunião técnica de quinta-feira, 09:00 ([transcrição](../TRANSCRICAO.md)) |
| Documentos relacionados | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/README.md) · [Tracker](TRACKER.md) |

## Resumo e contexto

Atlas Comercial, MaxDistribuição e Nova Cargo pediram formalmente para ser notificados quando o status dos seus pedidos muda no OMS ([09:00] Marcos). Hoje eles consultam `GET /orders` de tempos em tempos. A feature faz o OMS enviar uma chamada HTTP assinada (webhook de saída) para um endpoint cadastrado pelo cliente sempre que um pedido dele entra em um status de interesse.

## Problema e motivação

- **CTX-01.** O polling torna a integração "lenta e cara" para os clientes ([09:00] Marcos).
- **CTX-02.** Risco comercial: a Atlas sinalizou que pode migrar para um concorrente se a entrega não sair até o fim do trimestre ([09:00] Marcos).
- **CTX-03.** O OMS não tem hoje nenhum mecanismo de notificação externa, eventos ou filas; a mudança de status é uma transação já pesada, que não pode esperar um sistema externo ([09:04] Bruno).

## Público-alvo e cenários de uso

**Público:** equipes de integração dos clientes B2B (consumidores do webhook), operadores do OMS que cadastram e acompanham os endpoints (usuários autenticados que representam o cliente, [09:32] Marcos) e administradores do OMS que tratam falhas definitivas ([09:36] Sofia).

| ID | Cenário | Fonte |
|---|---|---|
| CEN-01 | Uma transportadora assina apenas `SHIPPED` e `DELIVERED` e atualiza o rastreio do seu sistema sem consultar o OMS. | [09:33] Marcos |
| CEN-02 | Um cliente com vários sistemas cadastra mais de um endpoint e usa o `X-Webhook-Id` para saber qual cadastro recebeu cada envio. | [09:44] Sofia |
| CEN-03 | O endpoint do cliente fica duas horas fora do ar em manutenção planejada; os eventos chegam depois, por retentativa, sem ação manual. | [09:16] Diego |
| CEN-04 | O cliente vaza o segredo em um log da aplicação dele, pede um segredo novo pela API e migra seus sistemas em até 24 h sem perder eventos. | [09:22] Diego, [09:21] Sofia |
| CEN-05 | O cliente recebe o mesmo evento duas vezes e descarta a repetição pelo `X-Event-Id`, seguindo a orientação do portal do desenvolvedor. | [09:25] Diego, [09:26] Marcos |
| CEN-06 | O cliente investiga um aviso que não chegou consultando o histórico das últimas 100 entregas; um administrador reprocessa o evento que foi para a DLQ. | [09:34] Marcos, [09:18] Diego |

## Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta | Fonte |
|---|---|---|---|---|
| OBJ01 | Entregar a mudança de status em "tempo real" para o cliente | Latência ponta a ponta: do commit da transição até a resposta 2xx do receptor, medida no ensaio de aceite e depois em produção (métrica `webhook_e2e_latency_seconds` do FDD) | **p95 < 10 s** com receptor disponível; p99 acompanhado sem meta | Limite de 10 s: [09:02] Marcos. Escolha do p95 como estatística: proposta deste PRD, pois a reunião não fixou percentil |
| OBJ02 | Cumprir o prazo comercial da Atlas | Entrega em produção | Três sprints, incluindo revisão de segurança | [09:46] Larissa, [09:47] Larissa |

O polling de 2 s dá latência mínima de 2 s no pior caso ([09:10] Larissa); a meta vale para o fluxo normal, não para períodos em que o receptor está indisponível (nesse caso valem as retentativas).

## Escopo

### Incluso

- Cadastro, edição, listagem e remoção de endpoints de webhook por cliente.
- Envio outbound da mudança de status para os endpoints inscritos no novo status.
- Assinatura HMAC-SHA256 com segredo por endpoint e rotação.
- Retentativa automática, DLQ e replay administrativo.
- Histórico de entregas consultável pela API.

### Fora de escopo

| ID | Item | Situação na reunião | Fonte |
|---|---|---|---|
| EX01 | E-mail ao cliente quando o webhook falha repetidamente | Adiado para a próxima fase | [09:37] Larissa |
| EX02 | Dashboard visual para o cliente ver seus webhooks | Descartado; projeto separado do time de frontend | [09:40] Larissa |
| EX03 | Rate limiting de envio por cliente | Adiado: observar e decidir depois | [09:39] Larissa |
| EX04 | Arquivamento automático de eventos entregues (~30 dias) | Fora do escopo desta feature | [09:08] Diego |
| EX05 | Garantia de ordem global e múltiplos workers | Limitação conhecida; ordem só por pedido com um worker | [09:13] Larissa |
| EX06 | Webhooks de entrada (cliente enviando para o OMS) | Descartado: só saída | [09:02] Marcos |

## Requisitos funcionais

| ID | Requisito | Fonte |
|---|---|---|
| RF01 | Cadastrar um endpoint HTTPS para um cliente informado explicitamente na requisição autenticada (o JWT identifica o operador, não o cliente). O OMS gera o segredo e o devolve na criação. | [09:31] Marcos, [09:32] Larissa |
| RF02 | Editar o cadastro, inclusive a lista de status de interesse e o estado ativo. | [09:33] Bruno |
| RF03 | Remover um cadastro. | [09:33] Bruno |
| RF04 | Listar os cadastros de um cliente. | [09:33] Bruno |
| RF05 | Ao mudar o status de um pedido, gerar evento apenas para os endpoints ativos do cliente inscritos no novo status; sem inscritos, nada é gerado. | [09:34] Bruno |
| RF06 | Enviar evento JSON com `event_id`, `event_type`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e `total_cents`, sem itens. | [09:43] Diego |
| RF07 | Permitir ao cliente pedir um novo segredo pela API; o anterior continua válido por 24 h. | [09:21] Sofia |
| RF08 | Consultar as últimas 100 entregas de um endpoint, com resultado, payload, resposta e tempo de resposta. | [09:34] Marcos |
| RF09 | Retentar automaticamente entregas que falharem e, esgotadas as tentativas, guardar o evento em DLQ com payload, motivo e horário. | [09:15] Diego, [09:18] Diego |
| RF10 | Permitir a um ADMIN reprocessar manualmente um evento da DLQ, registrando quem fez o replay. | [09:18] Diego, [09:36] Sofia |
| RF11 | Enviar os headers `X-Event-Id`, `X-Webhook-Id`, `X-Timestamp`, `X-Signature` e `Content-Type: application/json`. | [09:44] Diego, [09:44] Sofia |

## Requisitos não funcionais

| ID | Requisito | Fonte |
|---|---|---|
| RN01 | Segurança: URL obrigatoriamente HTTPS; corpo assinado com HMAC-SHA256 e segredo exclusivo por endpoint. | [09:23] Sofia, [09:22] Sofia |
| RN02 | Payload limitado a 64 KB; acima disso, erro (sem truncar e sem enviar). | [09:24] Larissa |
| RN03 | Consistência: a mudança de status e o registro do evento são atômicos; o receptor fica fora da transação do pedido. | [09:40] Bruno |
| RN04 | Entrega at-least-once com `X-Event-Id` estável para deduplicação no cliente. | [09:26] Larissa |
| RN05 | Latência: worker consulta eventos a cada 2 s; meta de entrega em OBJ01. | [09:10] Larissa |
| RN06 | Timeout de 10 s por chamada ao receptor. | [09:42] Diego |
| RN07 | Resiliência: até 5 retentativas com intervalos 1 min, 5 min, 30 min, 2 h e 12 h (~15 h de cobertura). | [09:17] Larissa |
| RN08 | Ordem garantida apenas por pedido e enquanto houver um único worker. | [09:13] Larissa |
| RN09 | Operação: o worker roda em processo separado da API. | [09:11] Diego |

## Decisões e trade-offs

| Decisão | Trade-off aceito | ADR |
|---|---|---|
| Outbox no MySQL na mesma transação | Mais escrita e crescimento de tabela em troca de zero inconsistência e nenhuma infra nova | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| 5 retentativas com backoff até 12 h, depois DLQ | Cliente fora por mais de ~15 h depende de replay manual | [ADR-002](adrs/ADR-002-retentativas-e-dlq.md) |
| HMAC-SHA256 com segredo por endpoint e rotação de 24 h | OMS guarda segredos sensíveis e convive com duas chaves | [ADR-003](adrs/ADR-003-assinatura-por-endpoint.md) |
| At-least-once com `X-Event-Id` | O cliente assume a deduplicação | [ADR-004](adrs/ADR-004-entrega-e-deduplicacao.md) |
| Worker separado em polling de 2 s | Latência mínima de 2 s e consultas ociosas | [ADR-005](adrs/ADR-005-worker-separado.md) |
| Reuso dos padrões do OMS | Herda limitações das convenções atuais | [ADR-006](adrs/ADR-006-padroes-do-oms.md) |

## Dependências

| ID | Dependência | Fonte |
|---|---|---|
| DEP-01 | Revisão de segurança de pelo menos dois dias úteis antes do deploy (HMAC e geração de segredo). | [09:46] Sofia |
| DEP-02 | Portal do desenvolvedor documentando integração e deduplicação, a cargo de Produto. | [09:26] Marcos, [09:40] Marcos |
| DEP-03 | Confirmação do prazo com a Atlas (pediu fim de novembro). | [09:45] Marcos, [09:47] Marcos |
| DEP-04 | MySQL e Prisma existentes; nenhuma infraestrutura nova. | [09:07] Diego |

## Riscos e mitigação

Probabilidade e impacto são estimativas qualitativas da equipe para planejamento, não frequências medidas.

| ID | Risco | Probabilidade | Impacto | Mitigação | Fonte |
|---|---|---|---|---|---|
| RISCO-01 | Cliente indisponível por horas (manutenção) e perda de eventos | Média | Alto: integração desatualizada | Retentativas por ~15 h, DLQ e replay | [09:16] Diego |
| RISCO-02 | Vazamento do segredo do cliente | Média | Alto: avisos falsificáveis | Segredo por endpoint e rotação com 24 h de convivência | [09:22] Diego |
| RISCO-03 | Cliente não trata duplicatas e aplica o efeito duas vezes | Média | Médio | Destaque no portal do desenvolvedor; `X-Event-Id` estável | [09:25] Sofia, [09:26] Marcos |
| RISCO-04 | Prazo da Atlas não cabe em três sprints | Média | Alto: risco de churn | Estimativa por blocos e confirmação de prazo com o cliente | [09:46] Larissa, [09:47] Marcos |
| RISCO-05 | Rajadas de eventos sobrecarregam o receptor | Baixa | Médio | Observar volume; rate limiting fica como decisão futura | [09:38] Diego |

## Critérios de aceitação

| ID | Critério |
|---|---|
| CA-01 | Com dois endpoints de filtros diferentes, mudar um pedido para `SHIPPED` notifica somente o inscrito em `SHIPPED`. |
| CA-02 | Um erro ao registrar o evento mantém pedido e histórico no estado anterior. |
| CA-03 | No ensaio de aceite com receptor disponível, OBJ01 é atendido (p95 < 10 s). |
| CA-04 | Com o receptor fora do ar, as retentativas seguem os intervalos acordados e o evento termina na DLQ; um ADMIN faz o replay e o operador recebe 403. |
| CA-05 | O cliente de referência valida a assinatura antes e depois de uma rotação, e a chave antiga deixa de valer após 24 h. |
| CA-06 | Cadastro com URL `http://` é recusado. |
| CA-07 | O histórico de entregas mostra até 100 envios com resultado, payload, resposta e tempo. |

## Estratégia de testes e validação

- **Unitários** (Vitest, já usado pelo projeto): filtro de inscrição, renderização do payload, cálculo de `next_attempt_at`, assinatura HMAC.
- **Integração com MySQL**: atomicidade da outbox (CA-02), movimentação para DLQ e replay (CA-04).
- **Ponta a ponta** com receptor de teste: headers, assinatura, deduplicação, rotação (CA-01, CA-05, CA-06, CA-07) e medição de OBJ01 (CA-03).
- **Revisão de segurança** dedicada antes do deploy (DEP-01).
- Os critérios técnicos detalhados (CAT-01 a CAT-13) estão no [FDD](FDD.md#critérios-de-aceite-técnicos).
