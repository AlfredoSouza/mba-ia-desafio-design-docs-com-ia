# Tracker de rastreabilidade

Base: commit e7f6311b96ee3b21bf8cb7077f53a6e4045143eb e TRANSCRICAO.md intactos.

Cada ID identifica um item ou grupo coerente de detalhes no documento indicado. Fonte é a evidência primária; fontes complementares aparecem no próprio documento. Contratos e avaliações derivados estão explicitamente marcados como propostas, não como decisões da reunião. Exemplos sintéticos não são dados da aplicação.

## Cobertura e método

Foram indexados **164 itens identificados por ID**, com 164 linhas correspondentes (100% dos IDs declarados). Isso mede correspondência documental, não prova automaticamente cobertura semântica de cada frase; a revisão qualitativa considera também campos, fluxos, riscos e ressalvas agrupados nesses itens. Metadados editoriais e o relato do processo não são requisitos da feature.

- **142/164 linhas (86.6%)** têm fonte TRANSCRICAO, com timestamp e falante existentes.
- **22 linhas** têm fonte CODIGO, com caminhos existentes.
- O mesmo fato pode aparecer em alturas diferentes com IDs próprios; detalhes de implementação concentram-se no FDD.
- Questões abertas rastreiam a fala que originou a dúvida, sem atribuir à reunião uma resposta que ela não deu.

## Referências cruzadas

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-CTX-01 | docs/PRD.md | Contexto | Disponibilizar notificações outbound de mudanças de status dos pedidos aos clientes B2B do OMS. | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-01 | docs/PRD.md | Contexto | A consulta repetida deixa a integração lenta e cara. | TRANSCRICAO | [09:00] Marcos |
| PRD-USER-01 | docs/PRD.md | Contexto | Equipes de integração dos três clientes B2B cadastram um endpoint e escolhem os status relevantes, por exemplo SHIPPED e DELIVERED. | TRANSCRICAO | [09:00] Marcos |
| PRD-USER-02 | docs/PRD.md | Contexto | Operadores autenticados administram configurações e consultam histórico; administradores reprocessam falhas definitivas com auditoria. O vínculo customer é informado explicitamente, não derivado do JWT | TRANSCRICAO | [09:32] Larissa |
| PRD-OBJ-01 | docs/PRD.md | Objetivo / Métrica | Notificar mudanças com rapidez útil ao cliente: Tempo entre mudança e recepção inferior a 10 segundos, expectativa declarada em [09:02] Marcos | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo / Métrica | Preservar notificações de mudanças confirmadas: Mudança elegível e registro do evento confirmam ou revertem juntos | TRANSCRICAO | [09:06] Diego |
| PRD-OBJ-03 | docs/PRD.md | Objetivo / Métrica | Permitir migração da secret: Convivência da secret antiga por 24 horas após rotação | TRANSCRICAO | [09:21] Sofia |
| PRD-SCOPE-01 | docs/PRD.md | Requisito / Contexto | Configuração de webhooks por customer, filtros de status, notificação outbound, histórico de entregas, autenticação da mensagem, rotação, retry limitado e replay administrativo de DLQ | TRANSCRICAO | [09:31] Marcos |
| PRD-OUT-01 | docs/PRD.md | Fora de escopo | Email de aviso/fallback por falha | TRANSCRICAO | [09:37] Larissa |
| PRD-OUT-02 | docs/PRD.md | Fora de escopo | Dashboard visual | TRANSCRICAO | [09:40] Larissa |
| PRD-OUT-03 | docs/PRD.md | Fora de escopo | Rate limiting de envio | TRANSCRICAO | [09:39] Larissa |
| PRD-OUT-04 | docs/PRD.md | Fora de escopo | Múltiplos workers e ordenação global | TRANSCRICAO | [09:13] Diego |
| PRD-OUT-05 | docs/PRD.md | Fora de escopo | Arquivamento automático de entregues | TRANSCRICAO | [09:08] Diego |
| PRD-OUT-06 | docs/PRD.md | Fora de escopo | Webhooks inbound | TRANSCRICAO | [09:02] Marcos |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook com URL e lista de status; servidor gera e devolve a secret na criação. | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Associar cadastro a customer informado no body ou path, sem inferi-lo do JWT. | TRANSCRICAO | [09:32] Larissa |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Editar configuração por PATCH. | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Remover configuração por DELETE. | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Listar configurações de um customer por GET. | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Notificar apenas os status selecionados, filtrando no registro do evento; sem interessado, não registrar entrega. | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Consultar histórico com sucesso/falha, payload, resposta e tempo de resposta. | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Rotacionar secret por API, mantendo a anterior válida por 24h. | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Retentar falhas com backoff limitado e encaminhar esgotamento à DLQ, preservando evidências. Contagem exata a esclarecer no RFC. | TRANSCRICAO | [09:17] Larissa |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Reprocessar manualmente DLQ via endpoint ADMIN e auditar quem executou. | TRANSCRICAO | [09:18] Diego |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Identificar cada evento de forma estável para deduplicação pelo cliente. | TRANSCRICAO | [09:25] Diego |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Restringir configuração a usuários autenticados, aceitando as roles existentes nesta fase. | TRANSCRICAO | [09:36] Marcos |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Não acoplar mudança de status à disponibilidade HTTP do cliente. Registro do evento integra a transação do pedido. | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Autenticidade/integridade por HMAC-SHA256 e secret individual por endpoint; transporte HTTPS obrigatório. | TRANSCRICAO | [09:22] Sofia |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Payload máximo de 64KB; rejeitar excesso, sem truncar. | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Admitir duplicatas sob at-least-once; consumidor deduplica. Não prometer exactly-once. | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Encerrar tentativa HTTP após 10s e tratá-la como falha para retry. | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Preservar estado histórico da transição no evento, mesmo que o pedido mude antes da entrega. | TRANSCRICAO | [09:52] Larissa |
| PRD-DEC-01 | docs/PRD.md | Decisão / Contexto / Consequência | A arquitetura usa banco existente e worker independente para evitar dependência do receptor no fluxo do pedido. Aceita latência de polling e capacidade inicial de um worker em troca de menor custo operacional | TRANSCRICAO | [09:07] Diego |
| PRD-DEC-02 | docs/PRD.md | Decisão / Contexto / Consequência | A entrega admite duplicatas e tenta recuperação por uma janela limitada; depois requer atuação administrativa. | TRANSCRICAO | [09:15] Diego |
| PRD-DEP-01 | docs/PRD.md | Dependência | Equipes de Pedidos e Plataforma implementam integração e worker; Sofia revisa HMAC e geração de secret por pelo menos dois dias úteis antes do deploy. | TRANSCRICAO | [09:45] Marcos |
| PRD-DEP-02 | docs/PRD.md | Dependência | O cliente precisa disponibilizar endpoint HTTPS e implementar validação e deduplicação. Marcos documentará a integração no portal | TRANSCRICAO | [09:23] Sofia |
| PRD-RISK-01 | docs/PRD.md | Risco / Avaliação derivada | Receptor indisponível por horas | TRANSCRICAO | [09:16] Diego |
| PRD-RISK-02 | docs/PRD.md | Risco / Avaliação derivada | Secret vaza na integração | TRANSCRICAO | [09:21] Sofia |
| PRD-RISK-03 | docs/PRD.md | Risco / Avaliação derivada | Cliente trata duplicata como nova mudança | TRANSCRICAO | [09:25] Diego |
| PRD-RISK-04 | docs/PRD.md | Risco / Avaliação derivada | Volume ou receptor lento prejudica meta de latência | TRANSCRICAO | [09:38] Diego |
| PRD-AC-01 | docs/PRD.md | Critério de aceite / Validação | Usuário autenticado cadastra, edita, lista e remove configuração associada ao customer explícito; filtros selecionam somente notificações relevantes. | TRANSCRICAO | [09:33] Bruno |
| PRD-AC-02 | docs/PRD.md | Critério de aceite / Validação | Cliente recebe o evento de mudança elegível com identidade, assinatura e snapshot; em cenário saudável verifica-se a meta de menos de 10s. | TRANSCRICAO | [09:02] Marcos |
| PRD-AC-03 | docs/PRD.md | Critério de aceite / Validação | Falha gera registro consultável e segue a política de retry confirmada até sucesso ou DLQ. | TRANSCRICAO | [09:36] Sofia |
| PRD-AC-04 | docs/PRD.md | Critério de aceite / Validação | Rotação permite migração durante 24h e encerra validade anterior após a janela, conforme protocolo a revisar. | TRANSCRICAO | [09:21] Sofia |
| PRD-VAL-01 | docs/PRD.md | Critério de aceite / Validação | Validar jornadas com receptor controlado: cadastro e filtros; mudança de status; conferência de autenticidade; consulta de entregas; indisponibilidade e recuperação; replay por ADMIN; rotação. | TRANSCRICAO | [09:40] Bruno |
| RFC-PROP-01 | docs/RFC.md | Desenho derivado | Propomos materializar as decisões da reunião: outbox transacional no MySQL existente, worker único separado com polling de 2s, entrega at-least-once, retries limitados e DLQ persistida. | TRANSCRICAO | [09:48] Larissa |
| RFC-CTX-01 | docs/RFC.md | Contexto | Atlas Comercial, MaxDistribuição e Nova Cargo consultam repetidamente os pedidos e pedem notificação outbound em menos de 10s. | TRANSCRICAO | [09:00] Marcos |
| RFC-PROP-02 | docs/RFC.md | Desenho derivado | A transação da mudança de status também registra um snapshot do evento, apenas para endpoints do customer interessados no status de destino. | TRANSCRICAO | [09:06] Diego |
| RFC-PROP-03 | docs/RFC.md | Desenho derivado | Worker e API compartilham banco, stack e padrões, mas cada processo tem seu PrismaClient. | TRANSCRICAO | [09:11] Diego |
| RFC-PROP-04 | docs/RFC.md | Desenho derivado | As integrações recebem payload enxuto e autenticável, com secret por endpoint e rotação de 24h de convivência. O ID permite deduplicação, não exactly-once. Os contratos, erros e exemplos pertencem ao FDD | TRANSCRICAO | [09:22] Sofia |
| RFC-ALT-01 | docs/RFC.md | Alternativa / Trade-off | HTTP síncrono no service: Evitaria um worker, mas cliente lento bloquearia a transação e falha remota levantaria a questão de rollback de negócio. Descartado: [09:04] Bruno. | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa / Trade-off | Redis Streams: Acrescentaria infraestrutura e operação para um time pequeno; o MySQL existente atende a proposta de outbox. Descartado: [09:07] Larissa e Diego. | TRANSCRICAO | [09:07] Larissa |
| RFC-ALT-03 | docs/RFC.md | Alternativa / Trade-off | Trigger notificando o worker: Tentaria reduzir espera, mas não entrega o mecanismo externo desejado sem improvisação. Descartado: [09:09] Diego. | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa / Trade-off | Exactly-once: Reduziria a responsabilidade de deduplicação, mas exige coordenação dos dois lados. Descartado: [09:25] Diego. | TRANSCRICAO | [09:25] Diego |
| RFC-OPEN-01 | docs/RFC.md | Questão em aberto | Rate limiting de saída | TRANSCRICAO | [09:38] Diego |
| RFC-OPEN-02 | docs/RFC.md | Questão em aberto | Arquivamento de entregues | TRANSCRICAO | [09:08] Diego |
| RFC-OPEN-03 | docs/RFC.md | Questão em aberto | Escala com múltiplos workers | TRANSCRICAO | [09:13] Diego |
| RFC-OPEN-04 | docs/RFC.md | Questão em aberto | Cinco tentativas versus cinco intervalos | TRANSCRICAO | [09:17] Diego |
| RFC-OPEN-05 | docs/RFC.md | Questão em aberto | Ordenação durante retry | TRANSCRICAO | [09:12] Diego |
| RFC-OPEN-06 | docs/RFC.md | Questão em aberto | Secret antiga válida e formato de assinatura | TRANSCRICAO | [09:21] Sofia |
| RFC-OPEN-07 | docs/RFC.md | Questão em aberto | Autorização por customer | TRANSCRICAO | [09:32] Larissa |
| RFC-OPEN-08 | docs/RFC.md | Questão em aberto | Editar/remover endpoint com entregas pendentes | TRANSCRICAO | [09:33] Bruno |
| RFC-RISK-01 | docs/RFC.md | Risco / Avaliação derivada | Outbox reduz acoplamento com o receptor, mas aumenta escritas e manutenção no banco. A filtragem na inserção e os índices discutidos contêm trabalho desnecessário; arquivamento fica como dívida explícita | TRANSCRICAO | [09:08] Diego |
| RFC-RISK-02 | docs/RFC.md | Risco / Avaliação derivada | Receptor lento e backlogs podem ultrapassar a expectativa de menos de 10s, mesmo com polling de 2s e timeout de 10s. | TRANSCRICAO | [09:02] Marcos |
| RFC-RISK-03 | docs/RFC.md | Risco / Avaliação derivada | Duplicatas e secrets comprometidas exigem integração cuidadosa do cliente: deduplicação, verificação de assinatura e migração de chave. | TRANSCRICAO | [09:25] Diego |
| FDD-CTX-01 | docs/FDD.md | Contexto | O OMS já altera pedido, histórico e estoque em uma transação, mas não registra notificações externas. O novo caminho deve preservar essa atomicidade e retirar o HTTP remoto da execução síncrona de changeStatus | TRANSCRICAO | [09:04] Bruno |
| FDD-OBJ-01 | docs/FDD.md | Objetivo / Métrica | Registrar somente eventos elegíveis, processá-los fora da API, conservar o snapshot e a identidade entre tentativas, registrar resultados e permitir recuperação administrativa. | TRANSCRICAO | [09:34] Bruno |
| FDD-SCOPE-01 | docs/FDD.md | Desenho derivado | Inclui webhooks outbound de mudança de status, configuração por customer, filtros, entregas, rotação e replay. | TRANSCRICAO | [09:02] Marcos |
| FDD-INT-01 | docs/FDD.md | Integração com código | src/modules/orders/order.service.ts: Dentro de changeStatus, após atualizar pedido/histórico, chamar a função de publicação com o mesmo tx, refreshed, from e to, antes do retorno. | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração com código | src/modules/orders/order.status.ts: Preservar transições. Débito ocorre somente em PENDING→PAID; reposição em PAID/PROCESSING→CANCELLED. A fala genérica sobre estoque não implica débito em toda transição. | CODIGO | src/modules/orders/order.status.ts |
| FDD-INT-03 | docs/FDD.md | Integração com código | prisma/schema.prisma: Modelagem futura de configuração, outbox, DLQ e histórico de entregas, seguindo UUIDs e nomes SQL mapeados. O modelo atual não liga User a Customer. | CODIGO | prisma/schema.prisma |
| FDD-INT-04 | docs/FDD.md | Integração com código | src/config/database.ts: Reusar a criação de PrismaClient no processo do worker com o mesmo banco. Instâncias e pools são por processo, não objetos compartilhados entre API e worker. | CODIGO | src/config/database.ts |
| FDD-INT-05 | docs/FDD.md | Integração com código | src/app.ts: Compor repository/service/controller de webhooks junto aos demais. Prefixo público já existente: /api/v1. O limite de JSON de entrada de 1mb não substitui o teto de 64KB do evento de saída. | CODIGO | src/app.ts |
| FDD-INT-06 | docs/FDD.md | Integração com código | src/routes/index.ts: Registrar router de configuração e router administrativo no agregador, ampliando o tipo Controllers na implementação futura. | CODIGO | src/routes/index.ts |
| FDD-INT-07 | docs/FDD.md | Integração com código | src/middlewares/auth.middleware.ts: Reusar authenticate e requireRole('ADMIN'). req.user possui id, email e role; não possui customerId. | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-08 | docs/FDD.md | Integração com código | src/shared/errors/app-error.ts: Derivar erros do módulo com statusCode, errorCode e detalhes, preservando o envelope de erro existente. | CODIGO | src/shared/errors/app-error.ts |
| FDD-INT-09 | docs/FDD.md | Integração com código | src/middlewares/error.middleware.ts: Reusar serialização de AppError; não alterar o middleware central para cada erro de webhook. Falhas fora do módulo mantêm códigos existentes. | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-10 | docs/FDD.md | Integração com código | src/middlewares/validate.middleware.ts: Hoje converte Zod para VALIDATION_ERROR. | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-11 | docs/FDD.md | Integração com código | src/shared/logger/index.ts: Reusar Pino. A redação atual não cobre campos de secret de webhook; evitar registrá-los e revisar redação na futura implementação. | CODIGO | src/shared/logger/index.ts |
| FDD-INT-12 | docs/FDD.md | Integração com código | src/middlewares/request-logger.middleware.ts: Correlacionar requestId, userId, rota e duração com replay e criação de evento. Já há correlação por request, não tracing distribuído completo. | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-INT-13 | docs/FDD.md | Integração com código | src/shared/http/response.ts: Reusar {data, pagination} nas listagens, sem inventar novo envelope para objetos individuais. | CODIGO | src/shared/http/response.ts |
| FDD-INT-14 | docs/FDD.md | Integração com código | tests/orders.test.ts: Na implementação futura, estender a base de testes transacionais, de transição inválida e estoque insuficiente para verificar a outbox. Os testes não são alterados nesta entrega. | CODIGO | tests/orders.test.ts |
| FDD-MOD-01 | docs/FDD.md | Desenho derivado | Organização futura: módulo webhooks com controller/service/repository/routes/schemas, processador interno e uma nova entrada independente de worker, seguindo a proposta de [09:27] Bruno, [09:28] Bruno e… | TRANSCRICAO | [09:27] Bruno |
| FDD-DATA-01 | docs/FDD.md | Contrato ou desenho derivado | Configuração de webhook: UUID, customer, URL HTTPS, ativo, status de interesse, secret corrente e material de rotação. | TRANSCRICAO | [09:21] Bruno |
| FDD-DATA-02 | docs/FDD.md | Contrato ou desenho derivado | webhook_outbox: UUID do evento, endpoint destinatário, pedido/customer, snapshot, estado, criação, contador de envios, próxima elegibilidade e última falha. | TRANSCRICAO | [09:08] Diego |
| FDD-DATA-03 | docs/FDD.md | Contrato ou desenho derivado | webhook_dead_letter: Referência ao evento/endpoint, snapshot, motivo e timestamp de falha; retenção da identidade no replay é detalhamento derivado da deduplicação. Base: [09:18] Diego e [09:25] Diego. | TRANSCRICAO | [09:18] Diego |
| FDD-DATA-04 | docs/FDD.md | Contrato ou desenho derivado | Histórico de entregas: Evento, endpoint, tentativa, resultado, payload, resposta e tempo de resposta. Persistência por tentativa e nomes das colunas são proposta para atender a consulta de [09:34] Marcos. | TRANSCRICAO | [09:34] Marcos |
| FDD-DATA-05 | docs/FDD.md | Contrato ou desenho derivado | Snapshot: Persistir o corpo renderizado da transição. | TRANSCRICAO | [09:52] Larissa |
| FDD-FLOW-01 | docs/FDD.md | Desenho derivado | Fluxo derivado de [09:34] Bruno, [09:40] Bruno e [09:41] Bruno: 1. | TRANSCRICAO | [09:34] Bruno |
| FDD-FLOW-02 | docs/FDD.md | Desenho derivado | A publicação recebe Prisma.TransactionClient; a função proposta não deve usar o client global para inserir. | CODIGO | src/modules/orders/order.service.ts |
| FDD-FLOW-03 | docs/FDD.md | Desenho derivado | A cada 2s, buscar batch pequeno de pendentes elegíveis, mais antigos primeiro; marcar processamento, montar headers e enviar snapshot por HTTP ao endpoint HTTPS. | TRANSCRICAO | [09:08] Diego |
| FDD-FLOW-04 | docs/FDD.md | Desenho derivado | Proposta operacional derivada de [09:34] Marcos e [09:42] Diego: uma tentativa termina ao receber resposta ou atingir timeout de 10s; persistir status remoto (ou null sem resposta), duração e resultado. | TRANSCRICAO | [09:34] Marcos |
| FDD-FLOW-05 | docs/FDD.md | Desenho derivado | Falha após envio mas antes do registro de sucesso permite duplicata | TRANSCRICAO | [09:24] Diego |
| FDD-RETRY-01 | docs/FDD.md | Desenho derivado | Persistir a próxima elegibilidade, liberando o loop para outros eventos; a espera de horas não deve ser um bloqueio em memória. É detalhamento derivado do backoff persistente e processo separado | TRANSCRICAO | [09:15] Diego |
| FDD-RETRY-02 | docs/FDD.md | Desenho derivado | Ordenação: processar antigos primeiro sem considerar um retry futuro pode permitir SHIPPED antes de PROCESSING no mesmo pedido. | TRANSCRICAO | [09:12] Diego |
| FDD-DLQ-01 | docs/FDD.md | Desenho derivado | Esgotada a política confirmada, registrar payload, motivo e timestamp na tabela separada. | TRANSCRICAO | [09:18] Diego |
| FDD-DLQ-02 | docs/FDD.md | Desenho derivado | Replay autentica, verifica ADMIN, localiza a entrada, registra o usuário executor e recoloca o evento como pendente | TRANSCRICAO | [09:18] Diego |
| FDD-API-01 | docs/FDD.md | Contrato ou desenho derivado | Prefixo real /api/v1, conforme src/app.ts. | TRANSCRICAO | [09:32] Larissa |
| FDD-API-02 | docs/FDD.md | Contrato ou desenho derivado | Cadastro: contrato HTTP proposto e exemplos | TRANSCRICAO | [09:31] Marcos |
| FDD-API-03 | docs/FDD.md | Contrato ou desenho derivado | Edição: contrato HTTP proposto e exemplos | TRANSCRICAO | [09:33] Bruno |
| FDD-API-04 | docs/FDD.md | Contrato ou desenho derivado | Remoção: contrato HTTP proposto e exemplos | TRANSCRICAO | [09:33] Bruno |
| FDD-API-05 | docs/FDD.md | Contrato ou desenho derivado | Listagem por customer: contrato HTTP proposto e exemplos | TRANSCRICAO | [09:33] Bruno |
| FDD-API-06 | docs/FDD.md | Contrato ou desenho derivado | Histórico: contrato HTTP proposto e exemplos | TRANSCRICAO | [09:34] Marcos |
| FDD-API-07 | docs/FDD.md | Contrato ou desenho derivado | Rotação: contrato HTTP proposto e exemplos | TRANSCRICAO | [09:21] Sofia |
| FDD-API-08 | docs/FDD.md | Contrato ou desenho derivado | Replay administrativo: contrato HTTP proposto e exemplos | TRANSCRICAO | [09:18] Diego |
| FDD-EVENT-01 | docs/FDD.md | Desenho derivado | Evento outbound: contrato HTTP proposto e exemplos | TRANSCRICAO | [09:43] Diego |
| FDD-EVENT-02 | docs/FDD.md | Desenho derivado | Headers confirmados em [09:44] Diego e Sofia: / Header / Valor/semântica / / --- / --- / / Content-Type / application/json / / X-Event-Id / Mesmo UUID do corpo, usado para deduplicação / / X-Webhook-Id /… | TRANSCRICAO | [09:44] Diego |
| FDD-SEC-01 | docs/FDD.md | Desenho derivado | Calcular HMAC sobre os bytes exatos enviados; o receptor valida esses bytes com a secret compartilhada | TRANSCRICAO | [09:22] Sofia |
| FDD-SEC-02 | docs/FDD.md | Desenho derivado | HTTPS obrigatório; schema deve recusar HTTP. Limite confirmado: 64KB, com erro e sem truncamento | TRANSCRICAO | [09:23] Sofia |
| FDD-ERR-01 | docs/FDD.md | Contrato ou desenho derivado | Códigos próprios abaixo são propostas derivadas do prefixo e exemplos de [09:28] Bruno e [09:29] Larissa. | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | docs/FDD.md | Contrato ou desenho derivado | Erros compartilhados continuam reais: UNAUTHORIZED (401), FORBIDDEN (403), INTERNAL_SERVER_ERROR (500), CONFLICT/NOT_FOUND de Prisma sem tradução específica e erros de orders. | CODIGO | src/middlewares/error.middleware.ts |
| FDD-RES-01 | docs/FDD.md | Desenho derivado | Timeout confirmado de 10s, retries persistidos, DLQ e replay manual são as estratégias desta fase. Não existe fallback por email, nem retry indefinido | TRANSCRICAO | [09:42] Diego |
| FDD-OBS-01 | docs/FDD.md | Contrato ou desenho derivado | Métricas: latência entre evento/commit e primeira recepção, tempo de resposta HTTP, contagem de sucesso/falha, tentativas por entrega, pendentes e DLQ. | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-02 | docs/FDD.md | Contrato ou desenho derivado | Logs: reusar Pino para ciclo da tentativa com event_id, webhook_id, order_id, contador, duração, resultado e motivo. Replay inclui executor ADMIN para auditoria | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-03 | docs/FDD.md | Contrato ou desenho derivado | Tracing: o código fornece requestId no middleware, mas não tem SDK de tracing distribuído. | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-DEP-01 | docs/FDD.md | Dependência | O package.json exige Node >=20 e fixa Prisma 5.22.0, Express 4.21.1, Zod 3.23.8 e Pino 9.5.0; são versões do repositório, não recomendação de atualização. | CODIGO | package.json |
| FDD-DEP-02 | docs/FDD.md | Dependência | A implementação exigirá migration das entidades, deploy do processo de worker e revisão de Sofia. Estimativa registrada: três sprints incluindo segurança; revisão de pelo menos dois dias úteis antes do deploy | TRANSCRICAO | [09:46] Larissa |
| FDD-TEST-01 | docs/FDD.md | Critério de aceite / Validação | Commit de transição válida registra somente destinatários elegíveis; falha de inserção desfaz pedido, histórico e alterações aplicáveis de estoque. | TRANSCRICAO | [09:34] Bruno |
| FDD-TEST-02 | docs/FDD.md | Critério de aceite / Validação | Transição inválida/estoque insuficiente não gera evento; confirmar os estados atuais. | CODIGO | tests/orders.test.ts |
| FDD-TEST-03 | docs/FDD.md | Critério de aceite / Validação | Alterar pedido depois da inserção não altera snapshot; retry conserva event_id e corpo. | TRANSCRICAO | [09:52] Larissa |
| FDD-TEST-04 | docs/FDD.md | Critério de aceite / Validação | Timeout em 10s agenda retry; relógio controlado verifica cada intervalo e esgotamento segundo contagem aprovada; DLQ conserva evidência. | TRANSCRICAO | [09:42] Diego |
| FDD-TEST-05 | docs/FDD.md | Critério de aceite / Validação | OPERATOR recebe 403 no replay; ADMIN reenfileira e gera auditoria com identidade do executor. | TRANSCRICAO | [09:36] Sofia |
| FDD-TEST-06 | docs/FDD.md | Critério de aceite / Validação | Corpo alterado não valida HMAC; secrets de endpoints diferentes não se confundem; rotação valida migração durante 24h e expiração após a janela conforme protocolo aprovado. | TRANSCRICAO | [09:20] Sofia |
| FDD-TEST-07 | docs/FDD.md | Critério de aceite / Validação | Rejeitar URL HTTP e payload acima do teto; não truncar. Testar bytes UTF-8 nas fronteiras após fechar unidade. | TRANSCRICAO | [09:23] Sofia |
| FDD-TEST-08 | docs/FDD.md | Critério de aceite / Validação | Histórico mostra payload, sucesso/falha, resposta e duração, inclusive timeout sem resposta; consulta não retorna secrets na proposta. | TRANSCRICAO | [09:34] Marcos |
| FDD-TEST-09 | docs/FDD.md | Critério de aceite / Validação | Receptor saudável recebe evento em menos de 10s no cenário de validação; registrar carga e latências. Receptor indisponível segue retry, não esse tempo de sucesso. | TRANSCRICAO | [09:02] Marcos |
| FDD-TEST-10 | docs/FDD.md | Critério de aceite / Validação | Simular queda após HTTP e antes do ACK persistido; eventual reenvio conserva identidade. Reinício da API não encerra o worker. | TRANSCRICAO | [09:24] Diego |
| FDD-RISK-01 | docs/FDD.md | Risco / Avaliação derivada | Ordenação e latência entram em tensão quando evento anterior está em retry. | TRANSCRICAO | [09:12] Diego |
| FDD-RISK-02 | docs/FDD.md | Risco / Avaliação derivada | A rotação pode invalidar o consumidor antigo antes das 24h se o emissor mudar para assinatura única da nova chave. Revisar protocolo e testes de coexistência com Sofia antes de disponibilizar endpoint | TRANSCRICAO | [09:21] Sofia |
| FDD-RISK-03 | docs/FDD.md | Risco / Avaliação derivada | Qualquer role autenticada e customer explícito não equivalem a autorização por tenant. Registrar a limitação prevista, sem atribuir ao JWT uma proteção ausente; revisar exposição externa com Sofia e Marcos | TRANSCRICAO | [09:32] Larissa |
| FDD-RISK-04 | docs/FDD.md | Risco / Avaliação derivada | Acúmulo de outbox e respostas remotas aumenta armazenamento. | TRANSCRICAO | [09:08] Diego |
| ADR-001-CTX | docs/adrs/ADR-001-outbox-no-mysql.md | Contexto | Uma chamada HTTP dentro da mudança de status prolongaria a transação e vincularia a disponibilidade do OMS à do cliente | TRANSCRICAO | [09:04] Bruno |
| ADR-001-DEC | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão / Contexto / Consequência | Persistir o evento em webhook_outbox na mesma transação SQL de pedido, histórico e alterações aplicáveis de estoque. | TRANSCRICAO | [09:06] Diego |
| ADR-001-COD | docs/adrs/ADR-001-outbox-no-mysql.md | Integração com código | O ponto de extensão é OrderService.changeStatus em src/modules/orders/order.service.ts: utilizar o Prisma.TransactionClient recebido no callback de $transaction. | CODIGO | src/modules/orders/order.service.ts |
| ADR-001-ALT | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa / Trade-off | Envio síncrono foi descartado pelo bloqueio e acoplamento de falhas | TRANSCRICAO | [09:04] Bruno |
| ADR-001-CONS | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão / Contexto / Consequência | Positivas: atomicidade entre mudança e registro, usando o MySQL existente. | TRANSCRICAO | [09:08] Diego |
| ADR-002-CTX | docs/adrs/ADR-002-retry-com-backoff-e-dlq.md | Contexto | Clientes podem ficar indisponíveis por horas; desistir cedo perde notificações recuperáveis | TRANSCRICAO | [09:16] Diego |
| ADR-002-DEC | docs/adrs/ADR-002-retry-com-backoff-e-dlq.md | Decisão / Contexto / Consequência | Aplicar backoff crescente com os intervalos citados de 1m, 5m, 30m, 2h e 12h. | TRANSCRICAO | [09:17] Larissa |
| ADR-002-AMB | docs/adrs/ADR-002-retry-com-backoff-e-dlq.md | Questão em aberto | A reunião diz “5 tentativas” e fornece cinco esperas. | TRANSCRICAO | [09:17] Larissa |
| ADR-002-ALT | docs/adrs/ADR-002-retry-com-backoff-e-dlq.md | Alternativa / Trade-off | Retry indefinido foi descartado por manter eventos pendurados; três tentativas foram descartadas por cobrir uma janela curta | TRANSCRICAO | [09:15] Diego |
| ADR-002-CONS | docs/adrs/ADR-002-retry-com-backoff-e-dlq.md | Decisão / Contexto / Consequência | Positivas: janela de recuperação limitada e evidência para investigação. Negativas: atrasos podem chegar a horas e a DLQ exige intervenção. O replay requer ADMIN e auditoria do executor | TRANSCRICAO | [09:36] Sofia |
| ADR-003-CTX | docs/adrs/ADR-003-hmac-e-rotacao-de-secret.md | Contexto | O receptor precisa verificar origem e integridade de dados que atravessam o limite da infraestrutura | TRANSCRICAO | [09:19] Sofia |
| ADR-003-DEC | docs/adrs/ADR-003-hmac-e-rotacao-de-secret.md | Decisão / Contexto / Consequência | Assinar o corpo com HMAC-SHA256, usar uma secret por endpoint e permitir rotação com convivência da antiga durante 24h. Transmitir a assinatura em X-Signature | TRANSCRICAO | [09:20] Sofia |
| ADR-003-ALT | docs/adrs/ADR-003-hmac-e-rotacao-de-secret.md | Alternativa / Trade-off | Secret global foi explicitamente rejeitada: um vazamento comprometeria todos os clientes | TRANSCRICAO | [09:21] Sofia |
| ADR-003-CONS | docs/adrs/ADR-003-hmac-e-rotacao-de-secret.md | Decisão / Contexto / Consequência | Positivas: verificação do corpo e isolamento de secrets entre endpoints. | TRANSCRICAO | [09:46] Sofia |
| ADR-004-CTX | docs/adrs/ADR-004-at-least-once-e-event-id.md | Contexto | O receptor pode receber o evento mesmo que o emissor não consiga registrar a confirmação; uma nova tentativa pode duplicar a entrega | TRANSCRICAO | [09:24] Diego |
| ADR-004-DEC | docs/adrs/ADR-004-at-least-once-e-event-id.md | Decisão / Contexto / Consequência | Adotar at-least-once, gerar UUID quando o evento entra na outbox e enviá-lo em X-Event-Id. O consumidor deduplica pelo identificador, que permanece associado ao mesmo evento nas novas tentativas | TRANSCRICAO | [09:25] Diego |
| ADR-004-ALT | docs/adrs/ADR-004-at-least-once-e-event-id.md | Alternativa / Trade-off | Exactly-once foi descartado pela coordenação entre emissor e receptor e pela complexidade adicional | TRANSCRICAO | [09:25] Diego |
| ADR-004-CONS | docs/adrs/ADR-004-at-least-once-e-event-id.md | Decisão / Contexto / Consequência | Positivas: retries possíveis sem protocolo distribuído de confirmação. | TRANSCRICAO | [09:26] Marcos |
| ADR-005-CTX | docs/adrs/ADR-005-worker-separado-com-polling.md | Contexto | A notificação deve sair do caminho síncrono da API; a tolerância declarada pelos clientes é inferior a 10s | TRANSCRICAO | [09:02] Marcos |
| ADR-005-DEC | docs/adrs/ADR-005-worker-separado-com-polling.md | Decisão / Contexto / Consequência | Um worker em processo Node separado consulta pendentes antigos a cada 2s. Usa o mesmo banco e DATABASE_URL, com instância Prisma própria por processo | TRANSCRICAO | [09:09] Diego |
| ADR-005-ORD | docs/adrs/ADR-005-worker-separado-com-polling.md | Decisão / Contexto / Consequência | Começar com single-worker, leitura por created_at e limitação de ordenação por order_id; não há garantia global | TRANSCRICAO | [09:12] Diego |
| ADR-005-ALT | docs/adrs/ADR-005-worker-separado-com-polling.md | Alternativa / Trade-off | Trigger foi descartada porque não fornece o mecanismo de notificação externa desejado no MySQL | TRANSCRICAO | [09:09] Diego |
| ADR-005-CONS | docs/adrs/ADR-005-worker-separado-com-polling.md | Decisão / Contexto / Consequência | Positivas: operação simples e ciclo de vida independente da API. | TRANSCRICAO | [09:10] Larissa |
| ADR-006-CTX | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Contexto | A aplicação já separa controller, service, repository, routes e schemas por domínio, com erros e logging compartilhados | TRANSCRICAO | [09:27] Bruno |
| ADR-006-DEC | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Decisão / Contexto / Consequência | O futuro módulo de webhooks segue essa estrutura, usa Zod, AppError, Pino e prefixo WEBHOOK_ nos erros próprios. O replay reutiliza requireRole('ADMIN') | TRANSCRICAO | [09:28] Bruno |
| ADR-006-COD | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Integração com código | Referências reais: src/modules/orders/order.routes.ts exemplifica composição de rotas; src/shared/errors/app-error.ts aceita status e código customizados; src/middlewares/error.middleware.ts serializa… | CODIGO | src/shared/errors/app-error.ts |
| ADR-006-ALT | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Alternativa / Trade-off | Adicionar outra biblioteca de logging foi afastado por Bruno em [09:29]. | TRANSCRICAO | [09:29] Bruno |
| ADR-006-CONS | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Decisão / Contexto / Consequência | Positivas: integração familiar e menos convenções novas. | TRANSCRICAO | [09:30] Larissa |
| ADR-006-ERR | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Integração com código | src/middlewares/validate.middleware.ts transforma falhas Zod em VALIDATION_ERROR; NotFoundError em src/shared/errors/http-errors.ts fixa NOT_FOUND. | CODIGO | src/middlewares/validate.middleware.ts |
| ADR-007-CTX | docs/adrs/ADR-007-snapshot-do-payload.md | Contexto | Entre uma mudança de status e o envio, o pedido pode mudar novamente. Consultar apenas o estado atual faria o evento histórico descrever outro momento | TRANSCRICAO | [09:51] Bruno |
| ADR-007-DEC | docs/adrs/ADR-007-snapshot-do-payload.md | Decisão / Contexto / Consequência | Renderizar e persistir o payload ao inserir o evento na outbox. O snapshot descreve aquela transição; tentativas posteriores não consultam o pedido para reconstruir seu conteúdo | TRANSCRICAO | [09:52] Larissa |
| ADR-007-ALT | docs/adrs/ADR-007-snapshot-do-payload.md | Alternativa / Trade-off | Guardar apenas order_id e renderizar no envio foi discutido por Bruno em [09:51] e preterido pela preservação histórica em [09:52]. | TRANSCRICAO | [09:51] Bruno |
| ADR-007-CONS | docs/adrs/ADR-007-snapshot-do-payload.md | Decisão / Contexto / Consequência | Positivas: evento consistente com a mudança original. | TRANSCRICAO | [09:24] Larissa |
