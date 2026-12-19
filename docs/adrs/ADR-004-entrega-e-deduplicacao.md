# ADR-004 · Identificar reentregas pelo UUID do evento

## Status

Aceita na reunião de desenho. Implementação futura.

## Contexto

O receptor pode processar o evento e a confirmação se perder. O emissor precisa recuperar a entrega sem conseguir observar o commit do consumidor.

## Decisão

Adotar at-least-once. Gerar o UUID na outbox, enviar em X-Event-Id e conservá-lo nas reentregas. O consumidor registra os IDs que já processou.

## Alternativas consideradas

Exactly-once exigiria coordenação entre o OMS e cada cliente. A reunião descartou esse custo.

## Consequências

O emissor pode repetir chamadas após uma falha ambígua. O consumidor assume a deduplicação para evitar repetir efeitos de negócio.

Fonte principal: [09:25] Diego. Consulte o [tracker](../TRACKER.md).
