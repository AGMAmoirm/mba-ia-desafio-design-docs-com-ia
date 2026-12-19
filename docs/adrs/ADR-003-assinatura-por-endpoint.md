# ADR-003 · Assinar o corpo com uma chave por destino

## Status

Aceita na reunião de desenho. Implementação futura.

## Contexto

Cada cliente precisa verificar origem e integridade. Um segredo compartilhado por todos ampliaria o efeito de um vazamento.

## Decisão

Usar HMAC-SHA256 sobre os bytes do corpo, com segredo exclusivo do endpoint. A rotação mantém a chave antiga válida por 24 horas. A segurança precisa revisar a convenção de assinatura durante a sobreposição.

## Alternativas consideradas

Uma chave global simplifica a configuração, mas um único vazamento compromete os demais cadastros.

## Consequências

O isolamento limita o alcance de um incidente. A janela de migração exige gerir duas versões e documentar para o consumidor como validar a transição.

Fonte principal: [09:22] Sofia. Consulte o [tracker](../TRACKER.md).
