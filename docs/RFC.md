# RFC · Entrega assíncrona de eventos do OMS

| Metadado | Valor |
|---|---|
| Autor | Equipe de elaboração do desafio 04.05 |
| Data de elaboração | 19/12/2026 |
| Status | Proposta para revisão, com decisões da reunião incorporadas |
| Revisores previstos | Larissa (liderança técnica), Marcos (produto), Bruno (pedidos), Diego (plataforma) e Sofia (segurança) |

## TL;DR

Propomos registrar a intenção de notificar no mesmo commit que confirma a transição. Um processo independente entrega o evento, conserva a identidade nas retentativas e registra o resultado. O parceiro pode parar de consultar o OMS continuamente e ainda investigar avisos atrasados pela API de entregas.

## Contexto e problema

Os três parceiros B2B já consultam pedidos e consideram aceitável um atraso inferior a dez segundos. O problema atravessa duas fronteiras. O OMS controla a confirmação de uma mudança de estado, mas a disponibilidade do receptor depende de outra organização. Uma falha no cliente precisa aparecer no fluxo de entrega sem bloquear a venda ou desfazer um pedido válido.

Separar essas fronteiras introduz uma obrigação local: se o pedido mudou, deve existir evidência recuperável da intenção de avisar os destinos inscritos. Uma escrita após o commit deixaria um intervalo em que o processo poderia terminar com a mudança já visível e o aviso perdido. A inclusão do evento na transação elimina esse intervalo.

## Proposta técnica

**Produção.** O domínio de pedidos continua responsável pelas transições válidas e pelos efeitos no estoque. A configuração do cliente determina os destinos interessados. A outbox recebe os dados da transição enquanto o estado anterior e o novo ainda são conhecidos. Isso preserva o significado do evento mesmo se o pedido mudar novamente antes da entrega.

**Entrega.** Um único worker consulta o MySQL em intervalos curtos. Separar o processo permite reiniciar a API sem acoplar a ela a vida do consumidor. O polling acrescenta espera e custo de consulta, mas cabe no orçamento de latência em condições normais. O orçamento precisa ser medido com o worker ocupado: uma fila crescente pode consumir vários ciclos antes da primeira chamada.

**Recuperação.** A identidade pertence ao evento. Se o parceiro processar a chamada e a confirmação se perder, a próxima tentativa poderá repetir a entrega. O portal deve explicar a deduplicação aos integradores. Ao esgotar a política de tentativas, o operador pode investigar a falha persistida; o administrador decide quando reintroduzi-la na fila. Esse caminho preserva a auditabilidade sem prender indefinidamente o processamento normal.

**Confiança.** Cada destino verifica o corpo assinado com seu próprio segredo. A rotação precisa permitir migração sem interromper a integração. O time de segurança deve revisar esse contrato antes da publicação. A identidade do operador que cadastra um destino e o cliente proprietário desse destino são conceitos distintos no OMS atual.

## Alternativas consideradas

| Alternativa discutida | Benefício | Motivo do descarte |
|---|---|---|
| Chamar o cliente dentro da transação | Resposta imediata do receptor | O tempo externo prolonga a operação do pedido e a indisponibilidade do parceiro passa a interferir no commit. |
| Criar infraestrutura Redis Streams | Fila dedicada com consumidores | A equipe teria de operar infraestrutura adicional. O MySQL existente atende à persistência e à atomicidade exigidas. |
| Acordar o processo por trigger MySQL | Evitaria sondagens vazias | A trigger executa SQL. Acordar um consumidor externo exigiria um mecanismo adicional. |
| Exigir exactly-once | Simplificaria o tratamento de duplicatas no cliente | Dependeria de coordenação entre organizações. O ID estável permite que o consumidor controle o efeito duplicado. |

## Questões em aberto para a revisão

- **Taxa de saída.** Em que volume um destino passa a sofrer com rajadas? Observar o uso antes de escolher limites por cliente.
- **Escala e ordenação.** Se um worker deixar de atender à latência, quando particionar por pedido ou empregar locks? A aprovação desta fase pressupõe um worker. A ordem de seleção dos eventos tampouco resolve o caso de uma entrega antiga em retry.
- **Retenção.** Como arquivar registros entregues sem perder informação operacional? Trinta dias foi uma sugestão. A política ficou fora da primeira fase.

## Impacto e riscos

Produto passa a ter um contrato público e um parceiro capaz de investigar entregas. Plataforma assume outro processo e uma tabela sujeita a crescimento. Pedidos passa a depender da escrita local na outbox para confirmar transições com assinantes. A indisponibilidade do banco pode assim impedir uma mudança de status; uma falha remota, por sua vez, será tratada pelo worker. O ensaio de aceitação precisa separar os dois cenários.

A revisão deve confirmar o caminho de recuperação e a janela de troca de segredo com um consumidor de teste. Para liberar a implementação, produto e engenharia ainda precisam fechar as convenções explicitamente assinaladas no [FDD](FDD.md).

## Decisões relacionadas

- [ADR-001-outbox-no-mysql](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002-retentativas-e-dlq](adrs/ADR-002-retentativas-e-dlq.md)
- [ADR-003-assinatura-por-endpoint](adrs/ADR-003-assinatura-por-endpoint.md)
- [ADR-004-entrega-e-deduplicacao](adrs/ADR-004-entrega-e-deduplicacao.md)
- [ADR-005-worker-separado](adrs/ADR-005-worker-separado.md)
- [ADR-006-padroes-do-oms](adrs/ADR-006-padroes-do-oms.md)
