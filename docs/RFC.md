# RFC — Webhooks de notificação de pedidos

## Metadados

- Autor: Alfredo Souza, com assistência de IA (Codex).
- Data deste documento: 2026-11-27. A transcrição não informa data de calendário da reunião.
- Status: proposta para revisão; não representa aprovação posterior pelos participantes.
- Revisores propostos: Larissa (Tech Lead), Marcos (PM), Bruno (Pedidos), Diego (Plataforma) e Sofia (Segurança), participantes de `TRANSCRICAO.md`.
- Fontes: transcrição e código do commit `e7f6311b96ee3b21bf8cb7077f53a6e4045143eb`.
- Detalhamento: [FDD](FDD.md); produto: [PRD](PRD.md); evidências: [Tracker](TRACKER.md).

## Resumo executivo (TL;DR)

**RFC-PROP-01.** Propomos materializar as decisões da reunião: outbox transacional no MySQL existente, worker único separado com polling de 2s, entrega at-least-once, retries limitados e DLQ persistida. O receptor verifica HMAC-SHA256 e deduplica por `X-Event-Id`. CRUD autenticado gerencia endpoints; replay exige ADMIN. O documento submete à revisão a integração dessas decisões e as lacunas abaixo, sem reabrir escolhas já fechadas ([09:48] Larissa).

## Contexto e problema

**RFC-CTX-01.** Atlas Comercial, MaxDistribuição e Nova Cargo consultam repetidamente os pedidos e pedem notificação outbound em menos de 10s. Há risco comercial de migração da Atlas; o mecanismo precisa preservar a operação de pedidos mesmo quando o receptor está indisponível ([09:00] Marcos; [09:02] Marcos; [09:04] Bruno).

## Proposta técnica

**RFC-PROP-02.** A transação da mudança de status também registra um snapshot do evento, apenas para endpoints do customer interessados no status de destino. O commit torna o evento visível ao worker; rollback elimina ambos. Não se faz HTTP dentro da transação ([09:06] Diego; [09:34] Bruno; [09:52] Larissa).

```mermaid
flowchart LR
  A[API: mudança de status] --> B[(MySQL: pedido + histórico + outbox)]
  B --> C[Worker separado: polling 2s]
  C --> D[Endpoint HTTPS do cliente]
  D --> E{Resultado}
  E -->|Sucesso| F[Histórico de entrega]
  E -->|Falha| G[Retry com backoff]
  G --> C
  G -->|Limite esgotado| H[(DLQ)]
  I[Replay ADMIN auditado] --> H
  H -->|Reenfileiramento manual| B
```

**RFC-PROP-03.** Worker e API compartilham banco, stack e padrões, mas cada processo tem seu PrismaClient. Single-worker é a restrição inicial; escalar exige revisar ordenação e coordenação. O intervalo de 2s favorece a meta de latência, mas não a comprova sob backlog ou timeout remoto ([09:11] Diego; [09:12] Diego; [09:30] Bruno).

**RFC-PROP-04.** As integrações recebem payload enxuto e autenticável, com secret por endpoint e rotação de 24h de convivência. O ID permite deduplicação, não exactly-once. Os contratos, erros e exemplos pertencem ao FDD ([09:22] Sofia; [09:25] Diego; [09:43] Diego).

## Alternativas consideradas

| ID | Alternativa discutida | Trade-off e motivo do descarte |
| --- | --- | --- |
| RFC-ALT-01 | HTTP síncrono no service | Evitaria um worker, mas cliente lento bloquearia a transação e falha remota levantaria a questão de rollback de negócio. Descartado: [09:04] Bruno. |
| RFC-ALT-02 | Redis Streams | Acrescentaria infraestrutura e operação para um time pequeno; o MySQL existente atende a proposta de outbox. Descartado: [09:07] Larissa e Diego. |
| RFC-ALT-03 | Trigger notificando o worker | Tentaria reduzir espera, mas não entrega o mecanismo externo desejado sem improvisação. Descartado: [09:09] Diego. |
| RFC-ALT-04 | Exactly-once | Reduziria a responsabilidade de deduplicação, mas exige coordenação dos dois lados. Descartado: [09:25] Diego. |

## Questões em aberto

Os três primeiros pontos foram explicitamente adiados na reunião. Os demais são lacunas encontradas ao confrontar falas e implementação; não são decisões fictícias atribuídas ao time. Responsáveis abaixo são sugestões para a revisão.

| ID | Questão | Encaminhamento e efeito |
| --- | --- | --- |
| RFC-OPEN-01 | Rate limiting de saída ([09:38] Diego; [09:39] Larissa) | Diego e Larissa: observar volume e decidir depois; não implementar nesta fase. |
| RFC-OPEN-02 | Arquivamento de entregues ([09:08] Diego) | Diego: definir política em trabalho futuro. “30 dias ou assim” é sugestão, não obrigação fechada. |
| RFC-OPEN-03 | Escala com múltiplos workers ([09:13] Diego) | Larissa e Diego: particionamento/locks só em evolução posterior. |
| RFC-OPEN-04 | Cinco tentativas versus cinco intervalos ([09:17] Diego e Larissa) | Larissa e Diego: confirmar se são cinco envios ou cinco retries; bloqueia fechar o contador de esgotamento. |
| RFC-OPEN-05 | Ordenação durante retry ([09:12] Diego; [09:13] Larissa) | Bruno e Diego: esclarecer se evento posterior aguarda anterior por pedido e como DLQ/replay afetam a ordem. Bloqueia promessa de ordenação estrita. |
| RFC-OPEN-06 | Secret antiga válida e formato de assinatura ([09:21] Sofia; [09:44] Diego) | Sofia: definir como o emissor atende receptores ainda usando a chave antiga, codificação e rotações sobrepostas. Bloqueia contrato definitivo de rotação. |
| RFC-OPEN-07 | Autorização por customer ([09:32] Larissa; [09:37] Sofia) | Sofia e Marcos: o CRUD aceita qualquer role autenticada e customer explícito. Não existe vínculo usuário-cliente no modelo atual; não afirmar isolamento por tenant que o código não oferece. |
| RFC-OPEN-08 | Editar/remover endpoint com entregas pendentes ([09:33] Bruno) | Bruno e Larissa: definir destino de pendências e histórico antes de fechar PATCH/DELETE. A reunião definiu operações, não essa semântica. |

## Impacto e riscos

**RFC-RISK-01.** Outbox reduz acoplamento com o receptor, mas aumenta escritas e manutenção no banco. A filtragem na inserção e os índices discutidos contêm trabalho desnecessário; arquivamento fica como dívida explícita ([09:08] Diego; [09:34] Bruno).

**RFC-RISK-02.** Receptor lento e backlogs podem ultrapassar a expectativa de menos de 10s, mesmo com polling de 2s e timeout de 10s. A revisão deve distinguir latência normal, indisponibilidade e retry, sem inventar percentil ou volume contratual ([09:02] Marcos; [09:42] Diego).

**RFC-RISK-03.** Duplicatas e secrets comprometidas exigem integração cuidadosa do cliente: deduplicação, verificação de assinatura e migração de chave. O prazo estimado de três sprints inclui revisão de segurança de pelo menos dois dias úteis; a data de fim de novembro é expectativa comercial mencionada, não data de implantação comprovada ([09:25] Diego; [09:45] Marcos; [09:46] Larissa e Sofia; [09:47] Larissa).

## Decisões relacionadas

| ADR | Decisão |
| --- | --- |
| [ADR-001](adrs/ADR-001-outbox-no-mysql.md) | Atomicidade no MySQL |
| [ADR-002](adrs/ADR-002-retry-com-backoff-e-dlq.md) | Retry limitado e DLQ |
| [ADR-003](adrs/ADR-003-hmac-e-rotacao-de-secret.md) | HMAC e rotação |
| [ADR-004](adrs/ADR-004-at-least-once-e-event-id.md) | At-least-once e deduplicação |
| [ADR-005](adrs/ADR-005-worker-separado-com-polling.md) | Worker independente |
| [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes.md) | Reuso dos padrões |
| [ADR-007](adrs/ADR-007-snapshot-do-payload.md) | Snapshot na inserção |

Solicita-se revisão das questões abertas antes de implementar os comportamentos afetados. Não houve envio real deste documento aos participantes fictícios do cenário.
