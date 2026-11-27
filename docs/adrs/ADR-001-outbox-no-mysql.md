# ADR-001 — Outbox no MySQL

## Status

Aceita na reunião, [09:08] Larissa. Registro documental; implementação ainda não realizada.

## Contexto

**ADR-001-CTX.** Uma chamada HTTP dentro da mudança de status prolongaria a transação e vincularia a disponibilidade do OMS à do cliente ([09:04] Bruno).

## Decisão

**ADR-001-DEC.** Persistir o evento em `webhook_outbox` na mesma transação SQL de pedido, histórico e alterações aplicáveis de estoque. Falha ao inserir na outbox desfaz a mudança inteira. O envio ocorre depois, em worker separado ([09:06] Diego; [09:40] Bruno).

**ADR-001-COD.** O ponto de extensão é `OrderService.changeStatus` em `src/modules/orders/order.service.ts`: utilizar o `Prisma.TransactionClient` recebido no callback de `$transaction`. A função proposta na reunião, `publishWebhookEvent(tx, order, fromStatus, toStatus)`, participa da transação existente; não abre transação independente. O arquivo atual permanece intacto nesta entrega.

## Alternativas Consideradas

**ADR-001-ALT.** Envio síncrono foi descartado pelo bloqueio e acoplamento de falhas ([09:04] Bruno). Redis Streams foi descartado pelo custo operacional de infraestrutura adicional para um time pequeno ([09:07] Larissa e Diego).

## Consequências

**ADR-001-CONS.** Positivas: atomicidade entre mudança e registro, usando o MySQL existente. Negativas: novas escritas e crescimento da tabela; índices por status e `created_at` e leitura em batches pequenos reduzem o custo de busca. O arquivamento foi adiado; “30 dias ou assim” não constitui retenção fechada ([09:08] Diego). Trade-off: simplicidade operacional em troca da manutenção de uma fila persistida no banco. A atomicidade não garante sucesso do HTTP remoto.
