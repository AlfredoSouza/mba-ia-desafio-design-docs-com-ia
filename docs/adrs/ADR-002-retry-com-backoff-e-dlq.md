# ADR-002 — Retry com backoff e DLQ

## Status

Política aceita em [09:17] Larissa; contagem exata de envios pendente de esclarecimento.

## Contexto

**ADR-002-CTX.** Clientes podem ficar indisponíveis por horas; desistir cedo perde notificações recuperáveis ([09:16] Diego).

## Decisão

**ADR-002-DEC.** Aplicar backoff crescente com os intervalos citados de 1m, 5m, 30m, 2h e 12h. Após o limite, persistir payload, motivo e timestamp em `webhook_dead_letter`, separada da outbox. Reprocessamento manual via endpoint administrativo ([09:17] Larissa; [09:18] Diego).

**ADR-002-AMB.** A reunião diz “5 tentativas” e fornece cinco esperas. Cinco envios totais comportam quatro esperas; os cinco intervalos completos correspondem a cinco retries além do envio inicial, totalizando seis envios e 14h36 de espera. Não eliminar o último intervalo nem afirmar seis envios como decisão aceita. O [RFC](../RFC.md) registra a confirmação necessária, e o [FDD](../FDD.md) apresenta as duas leituras para teste após decisão.

## Alternativas Consideradas

**ADR-002-ALT.** Retry indefinido foi descartado por manter eventos pendurados; três tentativas foram descartadas por cobrir uma janela curta ([09:15] Diego; [09:16] Bruno e Diego). Marcar apenas `failed` na própria outbox foi preterido pela separação de evidências e da leitura operacional ([09:17] Larissa; [09:18] Diego).

## Consequências

**ADR-002-CONS.** Positivas: janela de recuperação limitada e evidência para investigação. Negativas: atrasos podem chegar a horas e a DLQ exige intervenção. O replay requer ADMIN e auditoria do executor ([09:36] Sofia e Larissa). Trade-off: custo finito de entrega automática em troca de tratamento manual das falhas definitivas; at-least-once não significa entrega eventual incondicional.
