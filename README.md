# Webhooks de mudança de status de pedidos

## Sobre o desafio

Atlas Comercial, MaxDistribuição e Nova Cargo querem receber mudanças de status sem consultar o OMS repetidamente. Esta entrega transforma a reunião entre produto, engenharia e segurança em uma proposta para revisão e implementação. O material de origem é a [transcrição](TRANSCRICAO.md) e o [enunciado da base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia/blob/e7f6311b96ee3b21bf8cb7077f53a6e4045143eb/README.md).

## Como navegar a entrega

| Leitura | Pergunta |
|---|---|
| [PRD](docs/PRD.md) | Para quem e em quais condições a notificação resolve o problema? |
| [RFC](docs/RFC.md) | Qual arquitetura a equipe deve revisar e quais alternativas foram descartadas? |
| [Seis ADRs](docs/adrs/README.md) | Qual foi o custo assumido em cada decisão? |
| [FDD](docs/FDD.md) | Onde integrar, como expor os contratos e como testar os casos de falha? |
| [Tracker](docs/TRACKER.md) | Qual fala ou trecho de código sustenta cada item? |

## Ferramentas de IA utilizadas

Codex auxiliou na leitura da transcrição, inspeção do repositório, redação, cruzamento das fontes e checagem dos documentos. A base do exercício é o commit `e7f6311`.

## Workflow adotado

Partimos das seis decisões da reunião e de seus custos. Conferimos a transação de pedidos e o JWT no código. Em seguida, elaboramos o PRD, a RFC e o FDD. Os itens do tracker foram registrados por documento, com o timestamp e a pessoa que defendeu ou confirmou o comportamento. Na revisão final, distinguimos obrigações, convenções de representação e questões ainda sem resposta.

## Prompts customizados

Instruções de revisão preparadas para o avaliador independente:

```text
Compare PRD, RFC e ADRs com a transcrição. Verifique especialmente customer_id,
prazo de recepção, limites de ordenação e cinco tentativas versus cinco esperas.
Para cada divergência, indique documento, trecho da fonte e correção.
```

```text
Revise o FDD como responsável pela integração no OMS. Confira changeStatus,
o conteúdo real do JWT, os erros e os contratos. Verifique uma amostra
do tracker e diferencie decisões da reunião de propostas para revisão.
```

## Iterações e ajustes

1. **Identidade.** A fala inicial de Marcos sugeria extrair o cliente do token. A correção de Larissa às 09:32 e o tipo de usuário em auth.middleware mostraram que o cadastro precisa indicar o cliente. O FDD registra separadamente a autorização de acesso a esse cliente.
2. **Retentativas.** Ao traduzir a ata em teste de fronteira, cinco intervalos exigiriam seis chamadas contando a inicial. Mantivemos os números da reunião e abrimos a definição da contagem para revisão, sem fixar uma sexta chamada como requisito.
3. **Ordem.** O processamento inicial por criação com um único worker deixa uma lacuna quando o evento mais antigo está em retry. O FDD separa essa situação da garantia de ordem global descartada na reunião.

O avaliador independente conferiu o enunciado, o código e uma amostra do tracker. O cruzamento das fontes foi ajustado após o parecer. Veja as [evidências de validação](docs/VALIDACAO.md).
