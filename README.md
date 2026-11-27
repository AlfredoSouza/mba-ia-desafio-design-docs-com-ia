# Da reunião ao documento — Webhooks de pedidos

## Sobre o desafio

Este repositório documenta o desenho de uma feature de notificações de mudança de status para o OMS fornecido pela Full Cycle. O trabalho transforma uma transcrição de reunião e o código existente em PRD, RFC, FDD, decisões arquiteturais e rastreabilidade, utilizando IA para análise e redação.

A entrega é exclusivamente documental. A transcrição, o código da aplicação, os testes e as configurações permanecem como no commit base `e7f6311b96ee3b21bf8cb7077f53a6e4045143eb`. O enunciado original está [no repositório da Full Cycle](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia/blob/e7f6311b96ee3b21bf8cb7077f53a6e4045143eb/README.md). Os documentos descrevem implementação futura; não afirmam que a feature foi codificada ou que passou por revisão real dos participantes do cenário.

## Ferramentas de IA utilizadas

- **GPT-6 Astra**: leitura da transcrição e do código, extração de decisões, elaboração dos documentos e revisão cruzada das evidências.

## Workflow adotado

1. Ler o enunciado no GitHub e a descrição na plataforma; confirmar entrega por URL de um fork público, com arquivos Markdown.
2. Clonar o repositório base para a área de trabalho e ler integralmente a transcrição. Mapear `changeStatus`, máquina de estados, JWT, erros, Zod, Prisma, logging, rotas e testes existentes.
3. Classificar decisões fechadas, requisitos, exclusões e dúvidas. Tratar correções ocorridas durante a reunião como correções: customer não vem do JWT.
4. Produzir sete ADRs, cobrindo as seis decisões centrais e o snapshot do payload. Consolidar arquitetura, alternativas e questões abertas no RFC.
5. Detalhar fluxos, contratos, exemplos, integração e validação no FDD. Consolidar problema, público, escopo e aceitação no PRD.
6. Atribuir IDs e construir o Tracker. Verificar que timestamps/falantes e caminhos citados existem, e separar decisões de propostas derivadas.
7. Revisar conteúdo e estrutura, verificar integridade dos arquivos protegidos e registrar este processo. Publicação e envio na plataforma são etapas de entrega, distintas da geração local.

## Prompts customizados

As instruções foram organizadas com as seguintes técnicas:

- **Zero-shot**: instruções diretas, sem exemplos prévios de documentos prontos como respostas esperadas.
- **Contextualização**: uso da transcrição e do código existente como fontes para fundamentar a documentação.
- **Decomposição da tarefa**: divisão do trabalho em extração de evidências, ADRs, RFC, FDD, PRD e Tracker.
- **Refinamento iterativo**: revisão dos documentos e ajustes a partir de inconsistências identificadas nas fontes e nos contratos propostos.

Os blocos abaixo são formulações reutilizáveis das instruções de análise e revisão aplicadas no trabalho assistido. Não são apresentados como transcrição literal de mensagens escritas pelo aluno nem como prompts do professor.

### 1. Extração orientada por evidências

```text
Leia TRANSCRICAO.md e os arquivos do OMS. Classifique cada achado como
requisito funcional, restrição, decisão fechada, alternativa descartada,
item adiado ou questão em aberto. Associe timestamp e falante ou caminho
real a cada achado. Dê precedência às correções posteriores da reunião.
Confira o JWT e o método changeStatus no código antes de descrever a integração.
Não transforme estimativas, exemplos ou sugestões em obrigações aprovadas.
Não altere src, prisma, tests, configurações ou TRANSCRICAO.md.
```

### 2. Redação em alturas distintas

```text
Produza primeiro os ADRs das decisões confirmadas. Use-os para elaborar
um RFC conciso para revisão, com alternativas reais e pontos abertos.
No FDD, detalhe transação, worker, retry, DLQ, contratos HTTP, erros e
integração com caminhos existentes. No PRD, concentre problema, público,
objetivos, escopo e critérios de aceitação. Identifique propostas de contrato
que a transcrição não especifica literalmente. Não atribua essas propostas
aos participantes como decisões fechadas. Gere IDs rastreáveis.
```

### 3. Revisão crítica de consistência

```text
Confronte os documentos com a fonte. Cinco tentativas combinam com cinco
intervalos de retry? Single-worker garante ordem durante retries?
Guardar a secret anterior basta para manter o consumidor antigo funcionando?
O middleware existente realmente gera códigos WEBHOOK_* para erros Zod?
A transação debita estoque em toda mudança ou só em transições específicas?
Remova certezas sem evidência, registre ambiguidades e confira os links.
Valide cobertura dos IDs no tracker e confirme com git diff que só README
e docs foram alterados. Não declare testes de aplicação como executados.
```

## Iterações e ajustes

O trabalho passou por **três ciclos principais de análise, produção e revisão**, com ajustes pontuais dentro deles. As correções abaixo foram feitas durante a análise e redação assistida; não se atribui ao aluno uma revisão manual que ainda não foi registrada.

1. **Contextualização e correção de interpretação.** A fala inicial sugeria customer implícito no JWT. A correção posterior de Larissa e o código de autenticação mostraram que o customer deve ser informado explicitamente. O contrato foi redigido com customer explícito. Também foi evitada a simplificação de que toda mudança de status debita estoque: o código restringe débito e reposição a transições específicas.
2. **Produção e revisão dos fluxos.** A política de retry não fecha matematicamente: cinco esperas completas significam seis envios contando o inicial. Em vez de ocultar a divergência, ADR, RFC e FDD passaram a registrar ambas as leituras. A ordenação com retry e a rotação com chave antiga válida foram tratadas como lacunas, evitando a conclusão superficial de que single-worker ou armazenamento da chave antiga resolvem sozinhos esses comportamentos.
3. **Revisão contra os padrões reais e rastreabilidade.** A alegação da reunião de que o middleware “pega nossos erros” foi confrontada com a implementação: Zod vira `VALIDATION_ERROR` e NotFoundError fixa `NOT_FOUND`. O FDD detalha adaptação local via AppError e conserva os códigos compartilhados de autenticação. Foram verificados exemplos JSON, links, fontes, IDs e arquivos protegidos; o Tracker registra o resultado quantitativo.

Outros refinamentos: não transformar “30 dias ou assim” em retenção obrigatória; não prometer 2s de latência ponta a ponta; não afirmar tracing distribuído existente; não apresentar os exemplos de endpoint, codificação HMAC ou unidade de KB como decisões literais da reunião.

## Como navegar a entrega

| Ordem | Documento | O que procurar |
| --- | --- | --- |
| 1 | [PRD](docs/PRD.md) | Problema, público, 12 requisitos funcionais, metas e escopo |
| 2 | [RFC](docs/RFC.md) | Proposta arquitetural, alternativas e pontos de revisão |
| 3 | [ADRs](docs/adrs/README.md) | Sete decisões com contexto, alternativas e consequências |
| 4 | [FDD](docs/FDD.md) | Fluxos, sete endpoints de gestão/consulta, evento outbound, erros e integração |
| 5 | [Tracker](docs/TRACKER.md) | Correspondência dos itens com a transcrição ou o código |
| 6 | [Transcrição](TRANSCRICAO.md) | Fonte primária intacta |

## Validação da entrega documental

- Sete ADRs, todos com Status, Contexto, Decisão, Alternativas Consideradas e Consequências.
- PRD com 12 requisitos funcionais, meta inferior a 10s, exclusões e riscos com probabilidade/impacto qualitativos explicitamente estimados.
- RFC com quatro alternativas discutidas e pontos explicitamente adiados, além das lacunas encontradas na revisão.
- FDD com sete endpoints documentados e 14 pontos de integração com caminhos reais; métricas, logs e tracing tratados separadamente.
- Tracker com **164 itens por ID**, sendo **142 (86,6%)** associados à transcrição e **22** ao código. Todos os IDs declarados estão cobertos; agrupamentos e limite da medição são explicados no próprio Tracker.
- Links relativos e exemplos JSON verificados; timestamps/falantes e arquivos fonte conferidos. `git diff --check` sem erro.
- Comparação Git confirma que código, configurações, testes e transcrição não foram alterados. Não foi necessário instalar dependências ou executar testes da aplicação, pois o entregável é documental. Cenários de testes descritos no FDD são planejamento para a implementação.

As seções exigidas pelo enunciado foram usadas como estrutura. Não foi fornecido um template adicional do curso. Os pontos em aberto refletem limites das evidências; o pacote não inventa uma aprovação técnica para encerrá-los.

## Publicação e entrega

O formato exigido pela plataforma é um **fork público deste repositório**, contendo este README e os documentos. A área de entrega recebe a URL completa do fork, incluindo `https://`.

Repositório de entrega: [AlfredoSouza/mba-ia-desafio-design-docs-com-ia](https://github.com/AlfredoSouza/mba-ia-desafio-design-docs-com-ia).

Para submeter o desafio, inserir a URL completa desse fork na área de entrega da plataforma Full Cycle. Publicar no GitHub e enviar na plataforma são etapas distintas; a publicação não realiza a submissão automaticamente.
