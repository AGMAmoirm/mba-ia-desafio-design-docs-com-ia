# PRD · Avisos de mudança de status

## Resumo e contexto

Atlas Comercial, MaxDistribuição e Nova Cargo consultam repetidamente os pedidos para descobrir se algo mudou. A Atlas sinalizou risco de migração. O OMS passará a avisar o sistema do parceiro quando um pedido atingir um status escolhido por ele.

## Problema e público-alvo

O intervalo entre consultas atrasa a atualização do cliente e cada consulta sem novidade tem custo. Uma transportadora pode, por exemplo, assinar SHIPPED e DELIVERED e atualizar seu acompanhamento. Quando o recebimento falhar, o operador investiga a entrega e um administrador decide se deve reenviá-la.

## Objetivo e métrica de sucesso

**OBJ01.** Um destino disponível deve receber a mudança em menos de 10 segundos. No aceite, registrar a diferença entre a confirmação da transição e a chegada ao receptor de teste. O tempo de resposta HTTP do receptor é outra medida. A reunião não fixou percentil nem prometeu esse prazo durante uma indisponibilidade.

## Escopo

Inclui inscrições autenticadas, notificação outbound de mudança de status, consulta de entregas, retentativa e intervenção administrativa. O cadastro recebe o cliente no corpo ou caminho. O JWT identifica o usuário operador.

### Fora de escopo

- **EX01.** E-mail de fallback foi adiado.
- **EX02.** O painel visual cabe a um projeto de frontend.
- **EX03.** Limitação de taxa por destino depende de observar o tráfego.

## Requisitos funcionais

| ID | Comportamento esperado |
|---|---|
| RF01 | Cadastrar um destino HTTPS para um cliente indicado na requisição autenticada. Devolver o segredo gerado pelo OMS na criação. |
| RF02 | Editar o cadastro e os status de interesse de cada destino. |
| RF03 | Remover uma inscrição quando o cliente encerrar a integração. |
| RF04 | Listar as inscrições de um cliente para que ele confira sua configuração. |
| RF05 | Na transição de pedido, selecionar os endpoints ativos do cliente inscritos no novo status. Ausência de assinantes produz zero notificações. |
| RF06 | Enviar o evento de saída com os dados da transição, identificador e total. O cliente consulta o pedido quando precisar dos itens. |
| RF07 | Permitir rotação do segredo por endpoint, com convivência da chave anterior durante 24 horas. |
| RF08 | Consultar as últimas 100 entregas de um endpoint, incluindo resultado, payload, resposta e tempo de resposta. |
| RF09 | Recuperar falhas transitórias com retentativas espaçadas e preservar a falha terminal para investigação. |
| RF10 | Permitir replay manual ao administrador e registrar quem solicitou o reenvio. |

## Requisitos não funcionais

| ID | Critério |
|---|---|
| RN01 | HTTPS obrigatório e assinatura por destino para que o parceiro verifique autenticidade e integridade. |
| RN02 | Limitar o corpo do evento a 64 KB. Exceder o teto gera erro. |
| RN03 | A confirmação da mudança e a gravação do evento são atômicas. A demora do parceiro fica fora da transação do pedido. |
| RN04 | Uma entrega pode se repetir. O cliente reconhece o mesmo evento pelo identificador estável. |

## Decisões e trade-offs

O parceiro troca polling por um endpoint receptor e assume a deduplicação. O OMS passa a operar uma fila persistente. O timeout evita que um destino lento ocupe o worker indefinidamente, mas uma tentativa posterior pode repetir um evento já recebido.

## Dependências e prazo

A equipe estimou três sprints incluindo revisão de segurança. Sofia pediu pelo menos dois dias úteis para essa revisão. A Atlas pediu fim de novembro; o PM ficou de confirmar o prazo com o cliente.

## Riscos e mitigação

Classificação qualitativa para planejamento, sem frequência histórica medida.

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Parceiro indisponível durante manutenção | Média | Alto: integração desatualizada | Retentar, conservar a falha terminal e oferecer replay administrativo. |
| Credencial de um endpoint exposta | Média | Alto: confiança no aviso comprometida | Isolar segredos por destino e oferecer rotação com migração de 24 h. |

## Critérios de aceitação e estratégia de testes

1. Cadastrar dois destinos com filtros distintos. Mudar um pedido para SHIPPED e medir OBJ01 no destino inscrito. Conferir que o outro não recebeu o aviso.
2. Induzir erro na gravação do evento e consultar pedido e histórico. Ambos devem conservar o estado anterior.
3. Simular manutenção do receptor, inspecionar o histórico e acompanhar a falha até a DLQ. Tentar replay como operador e depois como ADMIN. Conferir ator da operação e identidade estável da entrega.
4. Validar assinatura com o cliente de teste e exercitar a rotação antes e depois das 24 horas. Os contratos e pontos pendentes estão no [FDD](FDD.md).
