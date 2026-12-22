# ADR-003 · Assinar o corpo com HMAC-SHA256 e um segredo por endpoint, com rotação em 24 h

| Campo | Valor |
|---|---|
| Status | Aceita (decidida na reunião técnica; implementação futura; sujeita à revisão de segurança pedida em [09:46] Sofia) |
| Data da decisão | Reunião técnica de quinta-feira, [09:22] (a transcrição não registra o dia do mês) |
| Data do registro | 19/12/2026, revisado em 21/12/2026 |
| Decisores | Sofia (Segurança), Larissa (Tech Lead) |
| Consultados | Bruno (Pedidos), Diego (Plataforma) |
| Relacionadas | [ADR-004](ADR-004-entrega-e-deduplicacao.md), [ADR-006](ADR-006-padroes-do-oms.md) |

## Contexto e problema

O OMS vai enviar dados de pedidos para endpoints fora da sua infraestrutura. O cliente precisa conseguir validar que a requisição veio do OMS e que ninguém adulterou o payload no caminho ([09:19] Sofia). Clientes já vazaram segredo em log de aplicação ([09:22] Diego), então o desenho precisa limitar o estrago de um vazamento e permitir troca de segredo sem interromper a integração.

## Drivers da decisão

- Autenticidade e integridade verificáveis pelo cliente com bibliotecas comuns ([09:20] Sofia).
- Raio de impacto de um vazamento limitado a um único cadastro ([09:21] Sofia).
- Troca de segredo sem janela de indisponibilidade ([09:21] Sofia).

## Opções consideradas

1. **Segredo global da plataforma** para todos os endpoints (mencionada e rejeitada em [09:21] Sofia).
2. **Segredo por endpoint, sem rotação pela API** (troca só por recadastro). Opção plausível, não discutida explicitamente; incluída para explicitar o valor da rotação.
3. **Segredo por endpoint com rotação e período de convivência de 24 h** ([09:21] Sofia).

Em todas, o algoritmo é HMAC-SHA256 sobre o corpo do request, enviado em `X-Signature` ([09:20] Sofia).

## Decisão

**Opção 3.** "HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h" ([09:22] Sofia). O segredo é gerado pelo OMS e devolvido na criação do cadastro ([09:31] Marcos). A configuração guarda `url`, `secret`, `customer_id` e estado ativo ([09:21] Bruno, confirmado por Sofia). Ao rotacionar, a chave anterior continua válida por 24 h ([09:21] Sofia). URL precisa ser `https` ([09:23] Sofia), validada no schema Zod.

## Consequências

**Positivas**

- Um vazamento compromete apenas um endpoint; os demais clientes não são afetados.
- O cliente verifica com biblioteca padrão de mercado ([09:20] Sofia).
- A rotação permite reagir a um vazamento sem parar a integração.

**Negativas (trade-offs aceitos)**

- O OMS precisa armazenar segredos recuperáveis (para assinar), não apenas hashes: a tabela de endpoints vira dado sensível e não pode aparecer em logs.
- A janela de 24 h exige guardar duas versões do segredo e definir o contrato de assinatura durante a sobreposição (uma assinatura com a chave nova ou duas assinaturas). A reunião não fechou esse formato; fica para a revisão de segurança (questão aberta no FDD).
- Mais um endpoint público (`POST /webhooks/:id/rotate-secret`, proposta de caminho do FDD) e mais estados para testar.

## Prós e contras das opções

| Opção | Prós | Contras |
|---|---|---|
| 1. Segredo global | Configuração trivial | "Se vaza uma, vaza tudo" ([09:21] Sofia) |
| 2. Por endpoint, sem rotação | Isola vazamentos; simples | Troca exige recadastro e gera janela em que o cliente rejeita eventos legítimos |
| 3. Por endpoint com rotação de 24 h (escolhida) | Isola vazamentos e permite migração sem parada | Duas chaves ativas por até 24 h; contrato de assinatura na transição a definir |

## Confirmação

- Teste com cliente de referência: assinatura válida com o segredo atual; válida com o anterior até 24 h após a rotação; inválida depois (FDD, CAT-08).
- Teste de validação: URL `http://` é rejeitada com `WEBHOOK_INVALID_URL`.
- Revisão de segurança de pelo menos dois dias úteis antes do deploy ([09:46] Sofia).

## Mais informações

- Fontes: [09:19] Sofia, [09:20] Sofia, [09:21] Sofia, [09:21] Bruno, [09:22] Diego, [09:22] Sofia, [09:23] Sofia, [09:31] Marcos, [09:46] Sofia.
- Rastreabilidade: [TRACKER](../TRACKER.md).
