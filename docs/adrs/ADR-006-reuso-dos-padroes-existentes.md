# ADR-006 — Reuso dos padrões existentes

## Status

Aceita em [09:30] Larissa.

## Contexto

**ADR-006-CTX.** A aplicação já separa controller, service, repository, routes e schemas por domínio, com erros e logging compartilhados ([09:27] Bruno; [09:29] Bruno).

## Decisão

**ADR-006-DEC.** O futuro módulo de webhooks segue essa estrutura, usa Zod, AppError, Pino e prefixo `WEBHOOK_` nos erros próprios. O replay reutiliza `requireRole('ADMIN')` ([09:28] Bruno; [09:29] Larissa; [09:36] Larissa).

**ADR-006-COD.** Referências reais: `src/modules/orders/order.routes.ts` exemplifica composição de rotas; `src/shared/errors/app-error.ts` aceita status e código customizados; `src/middlewares/error.middleware.ts` serializa AppError; `src/shared/logger/index.ts` fornece Pino; `src/middlewares/auth.middleware.ts` fornece autenticação e `requireRole`.

## Alternativas Consideradas

**ADR-006-ALT.** Adicionar outra biblioteca de logging foi afastado por Bruno em [09:29]. Criar uma cadeia paralela de tratamento de erros seria uma alternativa de desenho plausível, não debatida como proposta formal: duplicaria a infraestrutura que Larissa decidiu reutilizar em [09:30].

## Consequências

**ADR-006-CONS.** Positivas: integração familiar e menos convenções novas. Negativas: o módulo deve adaptar erros específicos ao contrato existente. Trade-off: uniformidade exige reconhecer os limites reais dos componentes compartilhados.

**ADR-006-ERR.** `src/middlewares/validate.middleware.ts` transforma falhas Zod em `VALIDATION_ERROR`; `NotFoundError` em `src/shared/errors/http-errors.ts` fixa `NOT_FOUND`. Portanto, não basta usar essas classes para obter `WEBHOOK_INVALID_URL` ou `WEBHOOK_NOT_FOUND`. O FDD propõe adaptação local para AppError; autenticação compartilhada mantém seus códigos existentes.
