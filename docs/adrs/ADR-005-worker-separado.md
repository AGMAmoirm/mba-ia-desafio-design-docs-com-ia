# ADR-005 · Consultar a outbox em um processo independente

## Status

Aceita na reunião de desenho. Implementação futura.

## Contexto

O parceiro tolera alguns segundos de atraso. O ciclo de vida da API não deve comandar o ciclo de envio.

## Decisão

Um worker Node separado consulta o mesmo MySQL a cada 2 segundos, em pequenos lotes dos pendentes mais antigos. Cada processo mantém sua própria instância Prisma.

## Alternativas consideradas

Uma trigger MySQL executa SQL e não acorda diretamente um processo externo. Embutir o loop na API acopla reinícios e entrega.

## Consequências

O worker pode ser operado separadamente. O polling consome consultas mesmo sem tráfego e um único processo limita a vazão. A reunião circunscreve a ordenação ao pedido no cenário de um worker.

Fonte principal: [09:11] Diego. Consulte o [tracker](../TRACKER.md).
