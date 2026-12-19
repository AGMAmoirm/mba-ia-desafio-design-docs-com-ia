# ADR-002 · Limitar retentativas e preservar a falha terminal

## Status

Aceita na reunião de desenho. Implementação futura.

## Contexto

Clientes já ficaram duas horas indisponíveis em manutenção. Também existem destinos que podem nunca voltar.

## Decisão

Aplicar a política registrada como cinco tentativas e intervalos de 1 min, 5 min, 30 min, 2 h e 12 h. Após esgotamento, persistir payload, motivo e instante em tabela de cartas mortas (DLQ). Um administrador pode recolocar a entrega como pendente.

## Alternativas consideradas

Três tentativas encurtam demais a recuperação. Repetição indefinida mantém destinos abandonados em circulação. Um simples estado de falha na outbox mistura investigação e entrega.

## Consequências

Falhas ficam investigáveis e o replay recupera uma entrega. A espera pode durar horas e a operação assume uma fila manual. Confirmar a contagem da primeira chamada antes de codificar o agendamento.

Fonte principal: [09:17] Larissa. Consulte o [tracker](../TRACKER.md).
