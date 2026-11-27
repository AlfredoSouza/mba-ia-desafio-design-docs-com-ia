# ADR-007 — Snapshot do payload na inserção

## Status

Aceita em [09:52] Larissa, Diego e Bruno.

## Contexto

**ADR-007-CTX.** Entre uma mudança de status e o envio, o pedido pode mudar novamente. Consultar apenas o estado atual faria o evento histórico descrever outro momento ([09:51] Bruno; [09:52] Larissa).

## Decisão

**ADR-007-DEC.** Renderizar e persistir o payload ao inserir o evento na outbox. O snapshot descreve aquela transição; tentativas posteriores não consultam o pedido para reconstruir seu conteúdo ([09:52] Larissa e Diego).

## Alternativas Consideradas

**ADR-007-ALT.** Guardar apenas `order_id` e renderizar no envio foi discutido por Bruno em [09:51] e preterido pela preservação histórica em [09:52].

## Consequências

**ADR-007-CONS.** Positivas: evento consistente com a mudança original. Negativas: maior ocupação da outbox e dados históricos persistidos; a política de arquivamento segue adiada. Trade-off: fidelidade histórica em troca de armazenamento. O payload enxuto, sem itens e com teto de 64KB, contém esse crescimento ([09:24] Larissa; [09:43] Diego). A forma física de preservar os bytes assinados é detalhamento do FDD, não decisão de armazenamento adicional tomada na reunião.
