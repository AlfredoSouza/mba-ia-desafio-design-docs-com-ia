# FDD — Sistema de webhooks de notificação de pedidos

Status: desenho para implementação e revisão. Data: 2026-11-27. Referências: [RFC](RFC.md), [ADRs](adrs/README.md), [Tracker](TRACKER.md).

## Contexto e motivação técnica

**FDD-CTX-01.** O OMS já altera pedido, histórico e estoque em uma transação, mas não registra notificações externas. O novo caminho deve preservar essa atomicidade e retirar o HTTP remoto da execução síncrona de `changeStatus` ([09:04] Bruno; [09:40] Bruno).

## Objetivos técnicos

**FDD-OBJ-01.** Registrar somente eventos elegíveis, processá-los fora da API, conservar o snapshot e a identidade entre tentativas, registrar resultados e permitir recuperação administrativa. Reutilizar os padrões existentes e manter os limites definidos na reunião ([09:34] Bruno; [09:48] Larissa; [09:52] Larissa).

## Escopo e exclusões

**FDD-SCOPE-01.** Inclui webhooks outbound de mudança de status, configuração por customer, filtros, entregas, rotação e replay. Exclui email de fallback, dashboard e rate limiting nesta fase; escala e arquivamento são evolução futura ([09:02] Marcos; [09:37] Larissa; [09:39] Larissa; [09:40] Larissa; [09:13] Diego; [09:08] Diego).

### Como interpretar este desenho

Decisões confirmadas têm origem na transcrição. Nomes de campos e formas HTTP não ditados na call são **propostas de contrato derivadas** dos requisitos citados, não fatos sobre uma API já existente. Exemplos usam dados sintéticos. Lacunas estão marcadas como pendentes e remetem ao RFC; não devem ser preenchidas silenciosamente durante a implementação. Os caminhos de código linkados abaixo existem no commit base. Componentes novos são indicados como futuros, sem links para arquivos inexistentes.

## Integração com o sistema existente

| ID | Arquivo real | Integração planejada |
| --- | --- | --- |
| FDD-INT-01 | [src/modules/orders/order.service.ts](../src/modules/orders/order.service.ts) | Dentro de `changeStatus`, após atualizar pedido/histórico, chamar a função de publicação com o mesmo `tx`, `refreshed`, `from` e `to`, antes do retorno. Falha propaga e desfaz tudo. Não inserir evento em `create` por inferência: a reunião especificou mudança de status. |
| FDD-INT-02 | [src/modules/orders/order.status.ts](../src/modules/orders/order.status.ts) | Preservar transições. Débito ocorre somente em PENDING→PAID; reposição em PAID/PROCESSING→CANCELLED. A fala genérica sobre estoque não implica débito em toda transição. |
| FDD-INT-03 | [prisma/schema.prisma](../prisma/schema.prisma) | Modelagem futura de configuração, outbox, DLQ e histórico de entregas, seguindo UUIDs e nomes SQL mapeados. O modelo atual não liga User a Customer. |
| FDD-INT-04 | [src/config/database.ts](../src/config/database.ts) | Reusar a criação de PrismaClient no processo do worker com o mesmo banco. Instâncias e pools são por processo, não objetos compartilhados entre API e worker. |
| FDD-INT-05 | [src/app.ts](../src/app.ts) | Compor repository/service/controller de webhooks junto aos demais. Prefixo público já existente: `/api/v1`. O limite de JSON de entrada de 1mb não substitui o teto de 64KB do evento de saída. |
| FDD-INT-06 | [src/routes/index.ts](../src/routes/index.ts) | Registrar router de configuração e router administrativo no agregador, ampliando o tipo `Controllers` na implementação futura. |
| FDD-INT-07 | [src/middlewares/auth.middleware.ts](../src/middlewares/auth.middleware.ts) | Reusar `authenticate` e `requireRole('ADMIN')`. `req.user` possui id, email e role; não possui customerId. |
| FDD-INT-08 | [src/shared/errors/app-error.ts](../src/shared/errors/app-error.ts) | Derivar erros do módulo com `statusCode`, `errorCode` e detalhes, preservando o envelope de erro existente. |
| FDD-INT-09 | [src/middlewares/error.middleware.ts](../src/middlewares/error.middleware.ts) | Reusar serialização de AppError; não alterar o middleware central para cada erro de webhook. Falhas fora do módulo mantêm códigos existentes. |
| FDD-INT-10 | [src/middlewares/validate.middleware.ts](../src/middlewares/validate.middleware.ts) | Hoje converte Zod para `VALIDATION_ERROR`. Para prefixo do domínio, adaptar a validação local de webhooks para emitir AppError, reutilizando schemas Zod. Não prometer conversão automática pelo middleware atual. |
| FDD-INT-11 | [src/shared/logger/index.ts](../src/shared/logger/index.ts) | Reusar Pino. A redação atual não cobre campos de secret de webhook; evitar registrá-los e revisar redação na futura implementação. |
| FDD-INT-12 | [src/middlewares/request-logger.middleware.ts](../src/middlewares/request-logger.middleware.ts) | Correlacionar `requestId`, userId, rota e duração com replay e criação de evento. Já há correlação por request, não tracing distribuído completo. |
| FDD-INT-13 | [src/shared/http/response.ts](../src/shared/http/response.ts) | Reusar `{data, pagination}` nas listagens, sem inventar novo envelope para objetos individuais. |
| FDD-INT-14 | [tests/orders.test.ts](../tests/orders.test.ts) | Na implementação futura, estender a base de testes transacionais, de transição inválida e estoque insuficiente para verificar a outbox. Os testes não são alterados nesta entrega. |

**FDD-MOD-01.** Organização futura: módulo `webhooks` com controller/service/repository/routes/schemas, processador interno e uma nova entrada independente de worker, seguindo a proposta de [09:27] Bruno, [09:28] Bruno e [09:11] Larissa. Nomes de arquivos futuros são desenho, não evidência de existência. O projeto ainda não possui script de worker.

## Modelo de dados proposto

Este quadro especifica responsabilidades e campos lógicos derivados; tipos físicos, índices compostos adicionais e política de exclusão dependem da revisão de modelagem. Não é uma migration executada.

| ID | Entidade futura | Dados e invariantes |
| --- | --- | --- |
| FDD-DATA-01 | Configuração de webhook | UUID, customer, URL HTTPS, ativo, status de interesse, secret corrente e material de rotação. URL/secret/customer/ativo vêm de [09:21] Bruno e Sofia; filtro de [09:33] Marcos; UUID de [09:51] Larissa. |
| FDD-DATA-02 | `webhook_outbox` | UUID do evento, endpoint destinatário, pedido/customer, snapshot, estado, criação, contador de envios, próxima elegibilidade e última falha. Estado e índices de status/created_at: [09:08] Diego; contador e elegibilidade são derivados do retry de [09:17]. Uma linha por entrega a endpoint é proposta de modelagem, para permitir resultados independentes por destino. |
| FDD-DATA-03 | `webhook_dead_letter` | Referência ao evento/endpoint, snapshot, motivo e timestamp de falha; retenção da identidade no replay é detalhamento derivado da deduplicação. Base: [09:18] Diego e [09:25] Diego. |
| FDD-DATA-04 | Histórico de entregas | Evento, endpoint, tentativa, resultado, payload, resposta e tempo de resposta. Persistência por tentativa e nomes das colunas são proposta para atender a consulta de [09:34] Marcos. |
| FDD-DATA-05 | Snapshot | Persistir o corpo renderizado da transição. Proposta: preservar também a representação de bytes enviada para que assinaturas e retries usem o mesmo corpo; não reserializar a partir do estado atual do pedido. Derivado de [09:52] Larissa e HMAC de [09:22] Sofia. |

## Fluxos detalhados

### 1. Criação do evento na outbox

**FDD-FLOW-01.** Fluxo derivado de [09:34] Bruno, [09:40] Bruno e [09:41] Bruno:

1. Autenticar e validar a mudança pelo fluxo atual de pedidos.
2. Dentro da transação atual, verificar pedido e transição; executar débito/reposição somente quando aplicável, atualizar pedido e criar histórico.
3. Consultar com o mesmo `tx` configurações ativas do customer cujo filtro inclua `toStatus`. Sem interessados, não inserir outbox.
4. Para cada destinatário elegível, gerar UUID e snapshot com os campos do contrato de evento. A unidade UUID por entrega é a proposta FDD-DATA-02; confirmar antes de definir deduplicação entre múltiplos endpoints.
5. Validar tamanho antes da persistência. Inserir com estado pendente usando `tx`; não efetuar HTTP nem abrir transação autônoma.
6. Commit registra mudança e eventos juntos. Qualquer erro de publicação aborta a transação. O retorno normal da mudança permanece o pedido atualizado.

```text
transaction(tx):
  aplicar fluxo atual de changeStatus
  refreshed = carregar pedido atualizado
  await publishWebhookEvent(tx, refreshed, from, to)
  return refreshed
```

**FDD-FLOW-02.** A publicação recebe `Prisma.TransactionClient`; a função proposta não deve usar o client global para inserir. `refreshed` já contém os valores atualizados. UUID não é sequência temporal: usar `created_at` para leitura, conforme [09:09] Diego; empate entre timestamps é lacuna de ordenação, não resolvido ordenando UUIDs.

### 2. Processamento pelo worker

**FDD-FLOW-03.** A cada 2s, buscar batch pequeno de pendentes elegíveis, mais antigos primeiro; marcar processamento, montar headers e enviar snapshot por HTTP ao endpoint HTTPS. O número do batch não foi definido. Um único processo é a restrição inicial ([09:08] Diego; [09:09] Diego; [09:11] Diego).

**FDD-FLOW-04.** Proposta operacional derivada de [09:34] Marcos e [09:42] Diego: uma tentativa termina ao receber resposta ou atingir timeout de 10s; persistir status remoto (ou null sem resposta), duração e resultado. Tratar 2xx como sucesso e não-2xx/erro de rede como falha é convenção proposta para revisão, pois a reunião não classificou status HTTP. Não adicionar exceções como “4xx nunca retenta” sem decisão explícita.

**FDD-FLOW-05.** Falha após envio mas antes do registro de sucesso permite duplicata ([09:24] Diego). Não gerar outro event_id. É necessário recuperar registros deixados em processamento por queda; mecanismo de lease, prazo de expiração e tratamento de tentativa indeterminada não foram decididos. Proposta a revisar: recuperação pelo único worker após comprovar encerramento da execução anterior, mantendo identidade e registrando resultado desconhecido. Não fazer reset cego enquanto o processo anterior puder enviar.

### 3. Retry

**FDD-RETRY-01.** Persistir a próxima elegibilidade, liberando o loop para outros eventos; a espera de horas não deve ser um bloqueio em memória. É detalhamento derivado do backoff persistente e processo separado ([09:15] Diego; [09:17] Diego; [09:11] Diego). Intervalos são os valores específicos da reunião; não substituir por uma fórmula `2^n`, pois a lista não forma progressão exponencial estrita.

| Leitura da fala | Envio inicial | Reenvios e esperas após falhas consecutivas | Total de envios | Espera acumulada |
| --- | --- | --- | --- | --- |
| Cinco tentativas totais | #1 | #2 +1m; #3 +5m; #4 +30m; #5 +2h | 5 | 2h36; sobra intervalo de 12h citado |
| Cinco retries após o inicial | #1 | #2 +1m; #3 +5m; #4 +30m; #5 +2h; #6 +12h | 6 | 14h36 |

As durações acima excluem tempo das requisições e fila. **RFC-OPEN-04 deve ser resolvida** para escolher a tabela de produção. Ambos os cenários são interpretações, nenhum é decisão nova deste documento.

**FDD-RETRY-02.** Ordenação: processar antigos primeiro sem considerar um retry futuro pode permitir SHIPPED antes de PROCESSING no mesmo pedido. Para cumprir ordem estrita seria necessário bloquear eventos posteriores daquele pedido/destino até resolver o anterior, com impacto em latência. Essa é uma alternativa de implementação a discutir em RFC-OPEN-05; não foi fechada na reunião ([09:12] Diego; [09:13] Larissa). Não prometer ordenação global ou recuperação automática da ordem após replay histórico.

### 4. DLQ e replay

**FDD-DLQ-01.** Esgotada a política confirmada, registrar payload, motivo e timestamp na tabela separada. Proposta de consistência derivada: numa transação, criar o registro DLQ e encerrar a pendência da outbox, evitando continuar enviando automaticamente o evento finalizado ([09:18] Diego).

**FDD-DLQ-02.** Replay autentica, verifica ADMIN, localiza a entrada, registra o usuário executor e recoloca o evento como pendente ([09:18] Diego; [09:36] Sofia). Preservar UUID/snapshot no replay é proposta coerente com a deduplicação de [09:25] Diego. Reinício do contador, prevenção de replay concorrente e marcação da entrada como reprocessada precisam ser implementados atomicamente; a modelagem exata é proposta derivada, não especificada na call. Replay agenda; não garante entrega HTTP imediata.

## Contratos públicos

### Convenções e autenticação

**FDD-API-01.** Prefixo real `/api/v1`, conforme `src/app.ts`. Exemplos usam camelCase para a API de configuração, seguindo os schemas atuais, e snake_case no evento, conforme a reunião. Nas rotas de configuração e consulta, usar `Authorization: Bearer <JWT>`; `Content-Type: application/json` quando houver corpo. O JWT identifica operador, não customer. A proposta coloca `customerId` no body do POST e na query do GET, opção permitida em [09:32] Larissa. CRUD acessível a qualquer role autenticada; replay somente ADMIN ([09:37] Sofia; [09:36] Larissa). Rotação e histórico seguem autenticação normal nesta proposta; política de propriedade permanece RFC-OPEN-07.

### Cadastro — FDD-API-02

Base: [09:31] Marcos e [09:32] Larissa. Rota e formato abaixo são proposta de contrato.

```http
POST /api/v1/webhooks
Authorization: Bearer <JWT>
Content-Type: application/json

{"customerId":"11111111-1111-4111-8111-111111111111","url":"https://cliente.example/webhooks/orders","statuses":["SHIPPED","DELIVERED"]}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{"id":"22222222-2222-4222-8222-222222222222","customerId":"11111111-1111-4111-8111-111111111111","url":"https://cliente.example/webhooks/orders","statuses":["SHIPPED","DELIVERED"],"active":true,"secret":"<secret-gerada-pelo-servidor>"}
```

Secret é gerada pelo servidor, não exigida do cliente. `active=true` é default proposto. Lista de status usa o enum existente; a proposta exige lista não vazia. Customer inexistente: 404; URL/status inválido: 400; sem JWT: 401. A reunião não pediu um webhook por customer: não impor essa unicidade. Secret não aparece nas listagens propostas.

### Edição — FDD-API-03

Base: [09:33] Bruno. Edição parcial de URL, filtro e ativo; não altera customer nem recebe secret nesta proposta.

```http
PATCH /api/v1/webhooks/22222222-2222-4222-8222-222222222222
Authorization: Bearer <JWT>
Content-Type: application/json

{"statuses":["DELIVERED"],"active":false}
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"22222222-2222-4222-8222-222222222222","customerId":"11111111-1111-4111-8111-111111111111","url":"https://cliente.example/webhooks/orders","statuses":["DELIVERED"],"active":false}
```

400 para formato inválido, 401 sem autenticação, 404 se ausente. Novos eventos usam o filtro vigente na inserção. Efeito sobre eventos já pendentes e URL previamente selecionada depende de RFC-OPEN-08.

### Remoção — FDD-API-04

Base: [09:33] Bruno; resposta sem corpo segue `src/modules/orders/order.controller.ts`.

```http
DELETE /api/v1/webhooks/22222222-2222-4222-8222-222222222222
Authorization: Bearer <JWT>

```

Requisição sem corpo. Resposta proposta:

```http
HTTP/1.1 204 No Content

```

Resposta sem corpo. 401 sem JWT; 404 se ausente. Remoção física versus lógica, histórico e entregas pendentes são RFC-OPEN-08; não escolher cascade que apague evidência por acidente. O contrato de sucesso só deve ser implementado depois dessa definição.

### Listagem por customer — FDD-API-05

Base: [09:33] Bruno. Paginação proposta segue o envelope de `src/shared/http/response.ts`.

```http
GET /api/v1/webhooks?customerId=11111111-1111-4111-8111-111111111111&page=1&pageSize=20
Authorization: Bearer <JWT>

```

Sem request body.

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":[{"id":"22222222-2222-4222-8222-222222222222","customerId":"11111111-1111-4111-8111-111111111111","url":"https://cliente.example/webhooks/orders","statuses":["SHIPPED","DELIVERED"],"active":true}],"pagination":{"page":1,"pageSize":20,"total":1,"totalPages":1}}
```

400 para query inválida e 401 sem JWT. Resultado vazio é 200 com `data:[]`. Default 20 e máximo 100 são proposta de reuso de `src/modules/orders/order.schemas.ts`, não limite decidido na reunião.

### Histórico — FDD-API-06

Base: [09:34] Marcos. Consulta por endpoint, proposta em ordem mais recente primeiro, até 100 por página; “últimos 100” não é política de retenção.

```http
GET /api/v1/webhooks/22222222-2222-4222-8222-222222222222/deliveries?page=1&pageSize=100
Authorization: Bearer <JWT>

```

Sem request body. `payload` abaixo segue o contrato completo do evento:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"data":[{"eventId":"33333333-3333-4333-8333-333333333333","attempt":1,"success":true,"payload":{"event_id":"33333333-3333-4333-8333-333333333333","event_type":"order.status_changed","timestamp":"2026-11-27T12:00:00.000Z","order_id":"44444444-4444-4444-8444-444444444444","order_number":"ORD-000001","from_status":"PROCESSING","to_status":"SHIPPED","customer_id":"11111111-1111-4111-8111-111111111111","total_cents":15000},"response":{"statusCode":200,"body":"ok"},"durationMs":125}],"pagination":{"page":1,"pageSize":100,"total":1,"totalPages":1}}
```

400 para query inválida, 401 sem JWT, 404 para webhook ausente. Sem resposta remota: `response:null`, `success:false`. Retenção e limite/redação do corpo remoto não foram definidos; revisar antes de persistir dados arbitrários sem limite.

### Rotação — FDD-API-07

Base: [09:21] Sofia. O caminho e o envelope são propostos; os 24h são requisito confirmado.

```http
POST /api/v1/webhooks/22222222-2222-4222-8222-222222222222/rotate-secret
Authorization: Bearer <JWT>
Content-Type: application/json

{}
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id":"22222222-2222-4222-8222-222222222222","secret":"<nova-secret-gerada>","previousSecretExpiresAt":"2026-11-28T12:00:00.000Z"}
```

O exemplo supõe rotação em 2026-11-27 às 12:00Z. 401 sem JWT e 404 para webhook ausente. Rotação não altera event_id ou corpo de eventos existentes. Implementação da coexistência depende de RFC-OPEN-06: apenas armazenar a chave anterior enquanto todos os envios usam assinatura só da nova não atende clientes ainda não migrados.

### Replay administrativo — FDD-API-08

Rota explicitamente discutida em [09:18] Diego, acrescida do prefixo existente. Autorização e auditoria: [09:36] Sofia.

```http
POST /api/v1/admin/webhooks/dead-letter/55555555-5555-4555-8555-555555555555/replay
Authorization: Bearer <JWT-ADMIN>
Content-Type: application/json

{}
```

```http
HTTP/1.1 202 Accepted
Content-Type: application/json

{"deadLetterId":"55555555-5555-4555-8555-555555555555","eventId":"33333333-3333-4333-8333-333333333333","status":"pending"}
```

202 é proposta para indicar reenfileiramento, não entrega. 401 sem JWT; 403 para OPERATOR; 404 se entrada inexistente; 409 proposto para replay já em andamento. Auditar `req.user.id`, DLQ e event_id. A aceitação não depende de chamar o receptor durante o request.

### Evento outbound — FDD-EVENT-01

Base: [09:43] Diego. Envio HTTP POST proposto ao endereço cadastrado. Snapshot de exemplo:

```json
{
  "event_id": "33333333-3333-4333-8333-333333333333",
  "event_type": "order.status_changed",
  "timestamp": "2026-11-27T12:00:00.000Z",
  "order_id": "44444444-4444-4444-8444-444444444444",
  "order_number": "ORD-000001",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "11111111-1111-4111-8111-111111111111",
  "total_cents": 15000
}
```

Não incluir itens; detalhes podem ser consultados no GET de pedido existente. Timestamp do corpo representa o evento e não muda no retry. O estado de origem e destino deriva da transição validada.

**FDD-EVENT-02.** Headers confirmados em [09:44] Diego e Sofia:

| Header | Valor/semântica |
| --- | --- |
| `Content-Type` | `application/json` |
| `X-Event-Id` | Mesmo UUID do corpo, usado para deduplicação |
| `X-Webhook-Id` | UUID do cadastro destinatário |
| `X-Signature` | HMAC-SHA256 do corpo; codificação e formato da convivência de chaves pendentes |
| `X-Timestamp` | Timestamp do envio; novo por tentativa, distinto do timestamp do evento |

**FDD-SEC-01.** Calcular HMAC sobre os bytes exatos enviados; o receptor valida esses bytes com a secret compartilhada ([09:22] Sofia). Não incluir implicitamente timestamp/header no material assinado: a reunião decidiu assinar o corpo. Portanto, `X-Timestamp` isolado não prova frescor criptográfico; o cliente pode usá-lo como informação, mas proteção contra replay também depende de deduplicação e eventual revisão de protocolo. Encoding da assinatura e de `X-Timestamp` precisa ser fechado com Sofia (RFC-OPEN-06).

**FDD-SEC-02.** HTTPS obrigatório; schema deve recusar HTTP. Limite confirmado: 64KB, com erro e sem truncamento ([09:23] Sofia; [09:24] Larissa). Convenção proposta para tornar testável: medir UTF-8 do corpo renderizado, teto de 65.536 bytes; a reunião não definiu KB decimal versus binário. Testar fronteira após confirmar unidade. Falha na preparação dentro da transação impede a mudança, conforme atomicidade; caso um registro inválido seja encontrado pelo worker, não enviar e registrar a falha para investigação, sem truncar silenciosamente.

## Matriz de erros previstos

**FDD-ERR-01.** Códigos próprios abaixo são propostas derivadas do prefixo e exemplos de [09:28] Bruno e [09:29] Larissa. Manter envelope real de AppError, por exemplo:

```json
{"error":{"code":"WEBHOOK_INVALID_URL","message":"Webhook URL must use HTTPS","details":{"field":"url"}}}
```

| Código proposto | Onde/HTTP da API | Situação e tratamento |
| --- | --- | --- |
| `WEBHOOK_VALIDATION_ERROR` | Configuração, 400 | UUID, enum, paginação ou formato inválido; adaptar Zod localmente. |
| `WEBHOOK_INVALID_URL` | POST/PATCH, 400 | URL inválida ou sem HTTPS. |
| `WEBHOOK_NOT_FOUND` | Configuração/histórico/rotação, 404 | Cadastro inexistente. |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | POST, 404 | Customer informado não existe. |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | Publicação, 422 proposto | Snapshot acima do teto; falhar, sem truncar. |
| `WEBHOOK_SECRET_REQUIRED` | Worker, sem status HTTP público próprio | Material necessário à assinatura ausente; erro de consistência, não campo obrigatório de cadastro. |
| `WEBHOOK_DELIVERY_TIMEOUT` | Worker, sem resposta HTTP | Receptor não conclui em 10s; retry. |
| `WEBHOOK_DELIVERY_FAILED` | Worker, status remoto registrado | Erro de rede ou resposta classificada como falha; retry pela política confirmada. |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | Replay, 404 | Registro DLQ inexistente. |
| `WEBHOOK_REPLAY_CONFLICT` | Replay, 409 | Reenfileiramento concorrente/ativo; prevenção proposta. |

**FDD-ERR-02.** Erros compartilhados continuam reais: `UNAUTHORIZED` (401), `FORBIDDEN` (403), `INTERNAL_SERVER_ERROR` (500), `CONFLICT`/`NOT_FOUND` de Prisma sem tradução específica e erros de orders. Não renomeá-los para fingir que todo erro da infraestrutura já tem prefixo de módulo. Referências: `src/middlewares/error.middleware.ts` e `src/shared/errors/http-errors.ts`. Usar subclasses de AppError para códigos próprios; `ValidationError`/`NotFoundError` existentes fixam seus códigos.

## Estratégias de resiliência

**FDD-RES-01.** Timeout confirmado de 10s, retries persistidos, DLQ e replay manual são as estratégias desta fase. Não existe fallback por email, nem retry indefinido ([09:42] Diego; [09:15] Diego; [09:37] Larissa). Proposta derivada: não manter transação SQL aberta durante HTTP; gravar a tentativa após a rede, aceitando a janela de duplicação prevista em at-least-once. Queda de banco não deve ser marcada como sucesso de entrega persistido. Recuperação de processamento é FDD-FLOW-05.

## Observabilidade

As medidas abaixo são **desenho de instrumentação derivado**, não ferramentas ou SLOs adicionais aprovados na call.

**FDD-OBS-01.** Métricas: latência entre evento/commit e primeira recepção, tempo de resposta HTTP, contagem de sucesso/falha, tentativas por entrega, pendentes e DLQ. Derivam da meta de [09:02] Marcos, histórico de [09:34] Marcos e DLQ de [09:18] Diego. Medir timeout/retry separadamente; não inventar p95, taxa de sucesso ou volume garantido. Backlog e idade do pendente ajudam a avaliar rate limiting e capacidade futuros.

**FDD-OBS-02.** Logs: reusar Pino para ciclo da tentativa com event_id, webhook_id, order_id, contador, duração, resultado e motivo. Replay inclui executor ADMIN para auditoria ([09:29] Bruno; [09:36] Sofia). Não registrar secrets ou assinatura como campos de diagnóstico. Os nomes dos eventos de log e política de redação são proposta de implementação; não há necessidade de uma segunda biblioteca.

**FDD-OBS-03.** Tracing: o código fornece requestId no middleware, mas não tem SDK de tracing distribuído. Proposta: correlacionar requestId de origem, event_id, logs do worker e replay; persistência desse vínculo é desenho derivado de `src/middlewares/request-logger.middleware.ts`. Não apresentar OpenTelemetry, exporter ou propagação de `traceparent` como infraestrutura existente ou requisito decidido.

## Dependências e compatibilidade

**FDD-DEP-01.** O `package.json` exige Node >=20 e fixa Prisma 5.22.0, Express 4.21.1, Zod 3.23.8 e Pino 9.5.0; são versões do repositório, não recomendação de atualização. MySQL está definido em `prisma/schema.prisma`. A futura feature reutiliza essa stack e o padrão de módulos, sem introduzir Redis. Nenhuma dependência ou configuração foi modificada nesta entrega.

**FDD-DEP-02.** A implementação exigirá migration das entidades, deploy do processo de worker e revisão de Sofia. Estimativa registrada: três sprints incluindo segurança; revisão de pelo menos dois dias úteis antes do deploy ([09:46] Larissa e Sofia; [09:47] Larissa). Antes de codificar retry, ordenação e rotação, resolver RFC-OPEN-04/05/06; CRUD destrutivo depende também de RFC-OPEN-08.

## Critérios de aceite técnicos

São cenários de validação planejados, não resultados de testes executados nesta entrega documental.

| ID | Cenário e resultado esperado | Origem |
| --- | --- | --- |
| FDD-TEST-01 | Commit de transição válida registra somente destinatários elegíveis; falha de inserção desfaz pedido, histórico e alterações aplicáveis de estoque. | [09:34] Bruno; [09:40] Bruno |
| FDD-TEST-02 | Transição inválida/estoque insuficiente não gera evento; confirmar os estados atuais. | `tests/orders.test.ts` |
| FDD-TEST-03 | Alterar pedido depois da inserção não altera snapshot; retry conserva event_id e corpo. | [09:52] Larissa; [09:25] Diego |
| FDD-TEST-04 | Timeout em 10s agenda retry; relógio controlado verifica cada intervalo e esgotamento segundo contagem aprovada; DLQ conserva evidência. | [09:42] Diego; [09:17] Larissa; [09:18] Diego |
| FDD-TEST-05 | OPERATOR recebe 403 no replay; ADMIN reenfileira e gera auditoria com identidade do executor. | [09:36] Sofia e Larissa |
| FDD-TEST-06 | Corpo alterado não valida HMAC; secrets de endpoints diferentes não se confundem; rotação valida migração durante 24h e expiração após a janela conforme protocolo aprovado. | [09:20] Sofia; [09:21] Sofia |
| FDD-TEST-07 | Rejeitar URL HTTP e payload acima do teto; não truncar. Testar bytes UTF-8 nas fronteiras após fechar unidade. | [09:23] Sofia; [09:24] Larissa |
| FDD-TEST-08 | Histórico mostra payload, sucesso/falha, resposta e duração, inclusive timeout sem resposta; consulta não retorna secrets na proposta. | [09:34] Marcos; [09:21] Sofia |
| FDD-TEST-09 | Receptor saudável recebe evento em menos de 10s no cenário de validação; registrar carga e latências. Receptor indisponível segue retry, não esse tempo de sucesso. | [09:02] Marcos; [09:42] Diego |
| FDD-TEST-10 | Simular queda após HTTP e antes do ACK persistido; eventual reenvio conserva identidade. Reinício da API não encerra o worker. | [09:24] Diego; [09:11] Diego |

## Riscos e mitigação

**FDD-RISK-01.** Ordenação e latência entram em tensão quando evento anterior está em retry. Registrar decisão de bloqueio/liberação por pedido e testar PAID→PROCESSING→SHIPPED com falha intermediária; não considerar somente o caminho feliz ([09:12] Diego; [09:13] Larissa).

**FDD-RISK-02.** A rotação pode invalidar o consumidor antigo antes das 24h se o emissor mudar para assinatura única da nova chave. Revisar protocolo e testes de coexistência com Sofia antes de disponibilizar endpoint ([09:21] Sofia).

**FDD-RISK-03.** Qualquer role autenticada e customer explícito não equivalem a autorização por tenant. Registrar a limitação prevista, sem atribuir ao JWT uma proteção ausente; revisar exposição externa com Sofia e Marcos ([09:32] Larissa; [09:37] Sofia).

**FDD-RISK-04.** Acúmulo de outbox e respostas remotas aumenta armazenamento. Índices, filtro na inserção e acompanhamento do backlog mitigam; retenção e limites de resposta precisam de decisão, sem converter a sugestão de 30 dias em política fechada ([09:08] Diego; [09:34] Marcos e Bruno).
