# ADR-001 · Registrar o evento na transação do pedido

## Status

Aceita na reunião de desenho. Implementação futura.

## Contexto

Um pedido confirmado precisa gerar uma notificação mesmo que o destino esteja indisponível. O ponto de commit já reúne pedido e histórico.

## Decisão

Inserir o snapshot no MySQL com o mesmo cliente transacional de `changeStatus`. O commit torna pedido e evento visíveis juntos. A falha de escrita desfaz ambos.

## Alternativas consideradas

HTTP síncrono prolongaria a transação até a resposta do cliente. Redis Streams acrescentaria infraestrutura e ainda exigiria coordenar duas escritas.

## Consequências

O cliente lento sai do caminho do pedido. Em troca, o banco assume escritas e leituras adicionais e a equipe precisa observar o crescimento da tabela.

Fonte principal: [09:06] Diego. O ponto de extensão está em [OrderService](../../src/modules/orders/order.service.ts).
