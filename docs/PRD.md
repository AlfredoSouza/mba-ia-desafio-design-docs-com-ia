# PRD — Sistema de webhooks de notificação de pedidos

Status: documentação para revisão. Data: 2026-11-27. Origem: `TRANSCRICAO.md`; rastreabilidade no [Tracker](TRACKER.md). Arquitetura: [RFC](RFC.md). Contratos: [FDD](FDD.md).

## Resumo e contexto da feature

**PRD-CTX-01.** Disponibilizar notificações outbound de mudanças de status dos pedidos aos clientes B2B do OMS. Atlas Comercial, MaxDistribuição e Nova Cargo solicitaram a capacidade; hoje precisam consultar periodicamente a API ([09:00] Marcos; [09:02] Marcos).

## Problema e motivação

**PRD-PROB-01.** A consulta repetida deixa a integração lenta e cara. A Atlas sinalizou risco de migração para concorrente se a demanda não for atendida. O valor esperado é permitir reação às mudanças sem atualização manual ou polling contínuo; não foram medidos economia financeira, redução percentual de chamadas ou churn ([09:00] Marcos).

## Público-alvo e cenários de uso

**PRD-USER-01.** Equipes de integração dos três clientes B2B cadastram um endpoint e escolhem os status relevantes, por exemplo SHIPPED e DELIVERED. Seus sistemas recebem a notificação e consultam detalhes do pedido quando necessário ([09:00] Marcos; [09:33] Marcos; [09:43] Diego).

**PRD-USER-02.** Operadores autenticados administram configurações e consultam histórico; administradores reprocessam falhas definitivas com auditoria. O vínculo customer é informado explicitamente, não derivado do JWT ([09:32] Larissa; [09:34] Marcos; [09:36] Sofia; [09:37] Sofia).

## Objetivos e métricas de sucesso

| ID | Objetivo | Métrica e meta | Validação |
| --- | --- | --- | --- |
| PRD-OBJ-01 | Notificar mudanças com rapidez útil ao cliente | Tempo entre mudança e recepção inferior a **10 segundos**, expectativa declarada em [09:02] Marcos | Medir em receptor disponível e registrar carga do ensaio. Não foi definido percentil, volume ou SLA contratual; indisponibilidade segue retry. |
| PRD-OBJ-02 | Preservar notificações de mudanças confirmadas | Mudança elegível e registro do evento confirmam ou revertem juntos | Ensaios de commit/rollback; não confundir registro com sucesso no receptor ([09:06] Diego; [09:40] Bruno). |
| PRD-OBJ-03 | Permitir migração da secret | Convivência da secret antiga por **24 horas** após rotação | Validação de integração antes/durante/após janela, após fechar protocolo ([09:21] Sofia). |

## Escopo

### Incluso

**PRD-SCOPE-01.** Configuração de webhooks por customer, filtros de status, notificação outbound, histórico de entregas, autenticação da mensagem, rotação, retry limitado e replay administrativo de DLQ ([09:31] Marcos a [09:36] Larissa; [09:48] Larissa).

### Fora de escopo

| ID | Item | Disposição na reunião |
| --- | --- | --- |
| PRD-OUT-01 | Email de aviso/fallback por falha | Adiado para possível fase futura, [09:37] Larissa. |
| PRD-OUT-02 | Dashboard visual | Projeto separado de frontend; entrega atual só por endpoints, [09:40] Larissa. |
| PRD-OUT-03 | Rate limiting de envio | Observar e decidir depois, [09:39] Larissa. |
| PRD-OUT-04 | Múltiplos workers e ordenação global | Escala adiada e ausência de garantia global, [09:13] Diego e Larissa. |
| PRD-OUT-05 | Arquivamento automático de entregues | Fora desta feature; prazo de retenção não fechado, [09:08] Diego. |
| PRD-OUT-06 | Webhooks inbound | Os clientes querem receber notificações, não enviar eventos ao OMS, [09:02] Marcos. |

## Requisitos funcionais

| ID | Requisito | Evidência |
| --- | --- | --- |
| PRD-FR-01 | Cadastrar webhook com URL e lista de status; servidor gera e devolve a secret na criação. | [09:31] Marcos |
| PRD-FR-02 | Associar cadastro a customer informado no body ou path, sem inferi-lo do JWT. | [09:32] Larissa |
| PRD-FR-03 | Editar configuração por PATCH. | [09:33] Bruno |
| PRD-FR-04 | Remover configuração por DELETE. | [09:33] Bruno |
| PRD-FR-05 | Listar configurações de um customer por GET. | [09:33] Bruno |
| PRD-FR-06 | Notificar apenas os status selecionados, filtrando no registro do evento; sem interessado, não registrar entrega. | [09:33] Marcos; [09:34] Bruno |
| PRD-FR-07 | Consultar histórico com sucesso/falha, payload, resposta e tempo de resposta. | [09:34] Marcos |
| PRD-FR-08 | Rotacionar secret por API, mantendo a anterior válida por 24h. | [09:21] Sofia |
| PRD-FR-09 | Retentar falhas com backoff limitado e encaminhar esgotamento à DLQ, preservando evidências. Contagem exata a esclarecer no RFC. | [09:17] Larissa; [09:18] Diego |
| PRD-FR-10 | Reprocessar manualmente DLQ via endpoint ADMIN e auditar quem executou. | [09:18] Diego; [09:36] Sofia |
| PRD-FR-11 | Identificar cada evento de forma estável para deduplicação pelo cliente. | [09:25] Diego |
| PRD-FR-12 | Restringir configuração a usuários autenticados, aceitando as roles existentes nesta fase. | [09:36] Marcos; [09:37] Sofia |

## Requisitos não funcionais

| ID | Requisito | Evidência |
| --- | --- | --- |
| PRD-NFR-01 | Não acoplar mudança de status à disponibilidade HTTP do cliente. Registro do evento integra a transação do pedido. | [09:04] Bruno; [09:06] Diego |
| PRD-NFR-02 | Autenticidade/integridade por HMAC-SHA256 e secret individual por endpoint; transporte HTTPS obrigatório. | [09:22] Sofia; [09:23] Sofia |
| PRD-NFR-03 | Payload máximo de 64KB; rejeitar excesso, sem truncar. | [09:23] Sofia; [09:24] Larissa |
| PRD-NFR-04 | Admitir duplicatas sob at-least-once; consumidor deduplica. Não prometer exactly-once. | [09:24] Diego; [09:25] Diego |
| PRD-NFR-05 | Encerrar tentativa HTTP após 10s e tratá-la como falha para retry. | [09:42] Diego |
| PRD-NFR-06 | Preservar estado histórico da transição no evento, mesmo que o pedido mude antes da entrega. | [09:52] Larissa |

## Decisões e trade-offs principais

**PRD-DEC-01.** A arquitetura usa banco existente e worker independente para evitar dependência do receptor no fluxo do pedido. Aceita latência de polling e capacidade inicial de um worker em troca de menor custo operacional ([09:07] Diego; [09:09] Diego; [09:11] Diego). A justificativa completa está nos ADRs, não é repetida como contrato de produto.

**PRD-DEC-02.** A entrega admite duplicatas e tenta recuperação por uma janela limitada; depois requer atuação administrativa. O cliente assume deduplicação. Secret individual reduz alcance de vazamentos, enquanto 24h de convivência facilita migração e prolonga a validade da antiga ([09:15] Diego; [09:21] Sofia; [09:25] Diego).

## Dependências

**PRD-DEP-01.** Equipes de Pedidos e Plataforma implementam integração e worker; Sofia revisa HMAC e geração de secret por pelo menos dois dias úteis antes do deploy. A estimativa da reunião é de três sprints, incluindo revisão. Marcos confirma o prazo comercial; “fim de novembro” não especifica ano/data de release nesta transcrição ([09:45] Marcos; [09:46] Larissa e Sofia; [09:47] Marcos).

**PRD-DEP-02.** O cliente precisa disponibilizar endpoint HTTPS e implementar validação e deduplicação. Marcos documentará a integração no portal ([09:23] Sofia; [09:25] Diego; [09:26] Marcos). Conteúdo do portal e implementação do receptor não fazem parte deste pacote documental.

## Riscos e mitigação

Probabilidade e impacto são **avaliações qualitativas deste documento**, não medições nem classificações ditadas na reunião. As situações de origem constam na última coluna.

| ID | Risco | Probabilidade estimada | Impacto estimado | Mitigação | Origem |
| --- | --- | --- | --- | --- | --- |
| PRD-RISK-01 | Receptor indisponível por horas | Média | Alto: notificações atrasadas/DLQ | Retry limitado, histórico e replay administrativo | [09:16] Diego; [09:18] Diego |
| PRD-RISK-02 | Secret vaza na integração | Média | Alto: autenticidade comprometida naquele endpoint | Secret individual, rotação e revisão de segurança | [09:21] Sofia; [09:22] Diego; [09:46] Sofia |
| PRD-RISK-03 | Cliente trata duplicata como nova mudança | Média | Alto: efeitos repetidos | Identificador estável e destaque da deduplicação no portal | [09:25] Diego; [09:26] Marcos |
| PRD-RISK-04 | Volume ou receptor lento prejudica meta de latência | Média | Alto: perda de utilidade da notificação | Medir latência/backlog e revisar capacidade; rate limiting continua pendente | [09:38] Diego; [09:39] Larissa; [09:42] Diego |

## Critérios de aceitação

**PRD-AC-01.** Usuário autenticado cadastra, edita, lista e remove configuração associada ao customer explícito; filtros selecionam somente notificações relevantes. Critérios funcionais: PRD-FR-01 a PRD-FR-06 e PRD-FR-12.

**PRD-AC-02.** Cliente recebe o evento de mudança elegível com identidade, assinatura e snapshot; em cenário saudável verifica-se a meta de menos de 10s. São recusados HTTP e payload acima do teto. Critérios: PRD-OBJ-01, PRD-NFR-02/03/04/06 e PRD-FR-11.

**PRD-AC-03.** Falha gera registro consultável e segue a política de retry confirmada até sucesso ou DLQ. Replay rejeita OPERATOR e registra executor ADMIN. Critérios: PRD-FR-07/09/10 e PRD-NFR-05.

**PRD-AC-04.** Rotação permite migração durante 24h e encerra validade anterior após a janela, conforme protocolo a revisar. Critério: PRD-FR-08. Contagem de retries, ordenação com falhas e protocolo de rotação devem ser esclarecidos conforme o RFC, não assumidos como resolvidos pelo aceite documental.

## Estratégia de testes e validação

**PRD-VAL-01.** Validar jornadas com receptor controlado: cadastro e filtros; mudança de status; conferência de autenticidade; consulta de entregas; indisponibilidade e recuperação; replay por ADMIN; rotação. Injetar falha de persistência para demonstrar atomicidade e falha/timeout remoto para demonstrar desacoplamento. A matriz técnica no FDD deriva desses requisitos; estes são testes futuros, não ensaios executados nesta entrega ([09:40] Bruno; [09:42] Diego; [09:46] Larissa e Sofia).
