# ADR-006 · Estender os padrões de módulo do OMS

## Status

Aceita na reunião de desenho. Implementação futura.

## Contexto

O time já diagnostica os módulos por códigos de erro e logs comuns. O novo domínio também terá operações administrativas.

## Decisão

Seguir a organização controller/service/repository/routes/schemas. Usar Zod, Pino, AppError e middleware central. Adotar o prefixo WEBHOOK_ nos erros de domínio.

## Alternativas consideradas

Um subsistema com validação, logger e formato de erro próprios seria plausível, mas duplicaria convenções que o time já mantém.

## Consequências

As integrações preservam o envelope conhecido pelo operador. O módulo fica dependente das convenções do OMS e precisa adaptar seus erros específicos à fronteira existente.

Fonte principal: [09:30] Larissa. Consulte o [tracker](../TRACKER.md).
