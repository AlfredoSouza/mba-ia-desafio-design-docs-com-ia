# ADR-004 — At-least-once e identificação do evento

## Status

Aceita em [09:26] Larissa.

## Contexto

**ADR-004-CTX.** O receptor pode receber o evento mesmo que o emissor não consiga registrar a confirmação; uma nova tentativa pode duplicar a entrega ([09:24] Diego).

## Decisão

**ADR-004-DEC.** Adotar at-least-once, gerar UUID quando o evento entra na outbox e enviá-lo em `X-Event-Id`. O consumidor deduplica pelo identificador, que permanece associado ao mesmo evento nas novas tentativas ([09:25] Diego; [09:26] Larissa). A política de esgotamento permanece a do [ADR-002](ADR-002-retry-com-backoff-e-dlq.md).

## Alternativas Consideradas

**ADR-004-ALT.** Exactly-once foi descartado pela coordenação entre emissor e receptor e pela complexidade adicional ([09:25] Diego).

## Consequências

**ADR-004-CONS.** Positivas: retries possíveis sem protocolo distribuído de confirmação. Negativas: o cliente precisa implementar deduplicação; notificações podem repetir. Trade-off: menor complexidade na plataforma em troca de responsabilidade no consumidor. Marcos se comprometeu a destacar essa semântica na documentação do portal ([09:26] Marcos). Não prometer ordering global: a limitação por pedido e single-worker é tratada no ADR-005.
