# FDD · Webhooks de mudança de status

## Contexto, objetivos técnicos e escopo

Estender a transação de mudança de status, entregar um snapshot imutável e tornar as falhas investigáveis. A fase cobre gestão dos destinos, envio outbound, histórico e replay. E-mail, painel, arquivamento automático e limitação de taxa ficam para fases posteriores. Os exemplos abaixo são propostas de contrato nos pontos em que a reunião não definiu representação HTTP.

## Integração com o sistema existente

| Arquivo | Ponto de integração |
|---|---|
| [OrderService](../src/modules/orders/order.service.ts) | Em `changeStatus`, depois de atualizar pedido e histórico, chamar `publishWebhookEvent(tx, order, from, to)` antes do retorno. Usar o cliente transacional recebido. |
| [Máquina de estados](../src/modules/orders/order.status.ts) | Preservar validação, débito e reposição condicionais. Mudança rejeitada não produz evento. |
| [Modelo Prisma](../prisma/schema.prisma) | Associar configuração ao cliente e entregas ao endpoint. Reusar o enum de status. As tabelas de webhook são propostas. |
| [Autenticação](../src/middlewares/auth.middleware.ts) | O JWT contém id do usuário, e-mail e role. Autenticar as rotas e aplicar também `requireRole('ADMIN')` no replay. |
| [AppError](../src/shared/errors/app-error.ts) e [middleware de erros](../src/middlewares/error.middleware.ts) | Gerar erros de domínio via AppError e preservar o envelope de erro e o tratamento genérico de Zod e Prisma. |
| [Conexão](../src/config/database.ts) | O worker usa seu próprio PrismaClient com a mesma DATABASE_URL. |
| [Aplicação](../src/app.ts) | Registrar o módulo no roteador de /api/v1. Seguir controller, service e repository dos módulos atuais. |
| [Logger](../src/shared/logger/index.ts) | Usar Pino nas tentativas e na auditoria de replay. |

## Fluxos e persistência

1. **Cadastro.** Validar URL HTTPS, cliente e status. Gerar segredo exclusivo, gravar configuração e devolvê-lo ao criar. A edição altera filtros ou atividade. Confirmar na revisão a autorização do usuário sobre o cliente: o JWT não contém customer_id e o vínculo de propriedade não foi definido.
2. **Transição e outbox.** Selecionar os destinos ativos do cliente inscritos no novo status. Para cada destino, persistir a entrega pendente, UUID, referência ao endpoint, instante e corpo serializado na mesma transação. Passar o novo status explicitamente: o objeto lido antes do update contém o anterior. Falha local desfaz pedido, estoque aplicável, histórico e inserções. Sem assinantes, confirmar o pedido normalmente.
3. **Envio.** A cada 2 s selecionar um lote pequeno de pendentes elegíveis do mais antigo ao mais recente. Indexar estado e criação. Marcar em processamento, fazer o POST fora da transação do pedido e gravar duração, resposta e resultado. Sucesso HTTP 2xx é a convenção proposta. Uma queda após o envio pode exigir reentrega com o mesmo ID. Definir na revisão como recuperar o registro abandonado em processamento.
4. **Retry e DLQ.** Aplicar timeout HTTP de 10 s. Em falha, registrar contador, motivo e próximo instante elegível. A ata registra cinco tentativas e cinco esperas (1 min, 5 min, 30 min, 2 h, 12 h). Cinco esperas geram seis chamadas quando há uma inicial. Confirmar se a inicial conta no teto antes de fixar o teste de fronteira. Ao esgotar, transferir o snapshot, motivo e timestamp para DLQ separada e retirar da seleção normal na mesma operação transacional proposta.
5. **Replay.** ADMIN recoloca uma falha terminal como pendente. Conservar o ID e o snapshot e auditar usuário e instante. Definir na revisão o resultado de dois pedidos de replay da mesma entrada.

## Contratos públicos

Rotas de gestão relativas a `/api/v1`. Todas exigem `Authorization: Bearer <JWT>`. Corpos JSON usam `Content-Type: application/json`. C, W, D e E representam UUIDs de cliente, endpoint, entrada DLQ e evento. A tabela propõe grafia dos campos, códigos de sucesso e caminhos não ditados na reunião.

| Operação | Requisição de exemplo | Resposta de sucesso |
|---|---|---|
| POST /webhooks | `{"customer_id":"C","url":"https://cliente.example/oms","statuses":["SHIPPED"]}` | 201 · `{"id":"W","customer_id":"C","active":true,"secret":"<gerado>"}` |
| GET /webhooks?customer_id=C | Sem corpo | 200 · `[{"id":"W","url":"https://cliente.example/oms","statuses":["SHIPPED"],"active":true}]` |
| PATCH /webhooks/W | `{"statuses":["SHIPPED","DELIVERED"]}` | 200 · `{"id":"W","statuses":["SHIPPED","DELIVERED"],"active":true}` |
| DELETE /webhooks/W | Sem corpo | 204 · corpo vazio |
| POST /webhooks/W/rotate-secret | Sem corpo | 200 · `{"secret":"<novo>","previous_valid_until":"2026-06-02T10:00:00Z"}` |
| GET /webhooks/W/deliveries | Sem corpo | 200 · até 100 entradas recentes. Exemplo abaixo. |
| POST /admin/webhooks/dead-letter/D/replay | Sem corpo. JWT com role ADMIN | 202 · `{"event_id":"E","state":"pending"}` |

Entrada de histórico abreviada para mostrar o envelope:

```json
[{"event_id":"E","result":"delivered","payload":{"event_id":"E","to_status":"SHIPPED"},"response":{"status":204,"body":""},"duration_ms":84}]
```

### POST de saída para a URL cadastrada

Enviar Content-Type application/json, X-Event-Id igual ao UUID do corpo, X-Webhook-Id do destino, X-Timestamp do envio e X-Signature com HMAC-SHA256 sobre os bytes enviados. O receptor deduplica pelo ID. O timestamp do corpo acompanha a transição; o do header acompanha a tentativa. Confirmar com os clientes o formato textual da assinatura e como verificar as assinaturas durante a sobreposição de chaves de 24 h.

```json
{"event_id":"51a0b330-a43d-46e3-a859-f82707ecc587","event_type":"order.status_changed","timestamp":"2026-06-01T10:00:00Z","order_id":"932d916f-f3db-422e-bc86-4e54cbbdf6f7","order_number":"ORD-000023","from_status":"PROCESSING","to_status":"SHIPPED","customer_id":"31639ff4-28e3-42dc-8c4a-26c40991b771","total_cents":12500}
```

O payload omite os itens. O consumidor autorizado pode consultar GET /orders/:id. Medir o corpo serializado antes de enviar. Acima de 64 KB, registrar erro e preservar evidência, sem truncar nem transmitir.

## Matriz de erros

Mapeamento proposto. Os códigos internos do worker aparecem no diagnóstico de entrega.

| Condição | Código | Efeito |
|---|---|---|
| Destino inexistente em consulta ou alteração | WEBHOOK_NOT_FOUND | HTTP 404 |
| URL fora de HTTPS | WEBHOOK_INVALID_URL | HTTP 400; converter essa falha específica do schema em erro de domínio |
| Segredo indisponível para assinar | WEBHOOK_SECRET_REQUIRED | Registrar falha sem enviar |
| Corpo acima do teto | WEBHOOK_PAYLOAD_TOO_LARGE | Falha local sem POST; confirmar tratamento terminal |
| Receptor excede 10 s | WEBHOOK_DELIVERY_TIMEOUT | Registrar tentativa e agendar retry |
| Entrada de DLQ inexistente | WEBHOOK_DEAD_LETTER_NOT_FOUND | HTTP 404 |

O middleware existente atende token inválido e role insuficiente com 401 e 403. Exemplo do envelope de domínio: `{"error":{"code":"WEBHOOK_NOT_FOUND","message":"Webhook não encontrado"}}`.

## Dependências e compatibilidade

A proposta preserva o contrato de `changeStatus` descrito em COD-1, COD-2 e COD-10 do [tracker](TRACKER.md). O serviço continua validando a transição, aplicando as regras de estoque e registrando o histórico. O controller devolve HTTP 200 com o pedido atualizado, incluindo itens, histórico e cliente. Os consumidores atuais não precisam enviar novos campos nem conhecer o estado das entregas.

O cadastro dos endpoints e a outbox precisam estar disponíveis no MySQL antes de habilitar a publicação. O worker depende da mesma base e pode processar a fila depois do commit. A resposta ao cliente independe da disponibilidade do receptor HTTP.

| Cenário de regressão | Resultado esperado |
| --- | --- |
| Nenhum endpoint cadastrado, todos inativos ou sem inscrição no novo status | Confirmar a mudança válida com os efeitos atuais e zero entregas na outbox. |
| Há destinos inscritos, mas o worker está parado | Confirmar a mudança com uma entrega pendente por destino elegível. Ao voltar, o worker processa a fila. |
| A consulta aos destinos ou a gravação da outbox falha | Reverter a transação, inclusive estoque e histórico. Uma falha de consulta não equivale a uma lista vazia. |
| A transição é inválida | Preservar o erro de domínio existente e deixar pedido, estoque, histórico e outbox inalterados. |

## Resiliência e observabilidade

O fallback operacional é a DLQ com replay auditado. A seleção inicial por criação favorece a ordem por pedido com um worker. Confirmar se uma entrega antiga em retry deve bloquear as seguintes do mesmo pedido. Também é preciso decidir o destino de pendências após remoção ou desativação do cadastro.

**Métricas propostas:** tempo do commit à recepção no ensaio, idade da pendência mais antiga, duração HTTP, falhas por motivo e volume em DLQ. **Logs:** registrar tentativa, duração, resultado e IDs do evento e do endpoint com Pino. **Tracing:** correlacionar publicação, processamento e replay pelo ID do evento e associar a requisição de origem quando disponível. A reunião não escolheu backend de tracing. Omitir segredos dos registros.

## Critérios de aceite técnicos e riscos

- Induzir erro na gravação do evento. Conferir rollback do pedido, histórico e estoque pertinente. Repetir com mudança inválida e com filtro que exclui o novo status.
- Capturar o POST no receptor, conferir assinatura, cabeçalhos, payload e meta de latência. Mudar novamente o pedido antes do envio e verificar a preservação do primeiro snapshot.
- Simular confirmação perdida. Verificar UUID e corpo idênticos nas chamadas. Medir o atraso dos pedidos seguintes quando um receptor atinge o timeout.
- Avançar um relógio de teste pelos intervalos acordados. Conferir DLQ, replay auditado por ADMIN e recusa de OPERATOR. Fixar a quantidade de chamadas após a decisão sobre contagem.
- Ensaiar rotação no limite de 24 h e rejeição de URL HTTP e de corpo excessivo. A revisão de segurança precisa fechar autorização entre clientes e assinatura durante a troca. A revisão operacional precisa fechar a recuperação de entregas em processamento.
