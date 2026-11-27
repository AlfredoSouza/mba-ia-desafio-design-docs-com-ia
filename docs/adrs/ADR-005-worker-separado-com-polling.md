# ADR-005 — Worker separado com polling

## Status

Aceita em [09:10] Larissa e [09:11] Diego.

## Contexto

**ADR-005-CTX.** A notificação deve sair do caminho síncrono da API; a tolerância declarada pelos clientes é inferior a 10s ([09:02] Marcos; [09:11] Diego).

## Decisão

**ADR-005-DEC.** Um worker em processo Node separado consulta pendentes antigos a cada 2s. Usa o mesmo banco e `DATABASE_URL`, com instância Prisma própria por processo ([09:09] Diego; [09:30] Bruno). A reunião propõe uma nova entrada de worker e um script npm; ambos são componentes futuros, não arquivos implementados neste pacote.

**ADR-005-ORD.** Começar com single-worker, leitura por `created_at` e limitação de ordenação por `order_id`; não há garantia global ([09:12] Diego; [09:13] Larissa). A interação entre retry de evento antigo e evento posterior não foi detalhada. O FDD identifica essa lacuna; single-worker isoladamente não prova ordenação na presença de retries.

## Alternativas Consideradas

**ADR-005-ALT.** Trigger foi descartada porque não fornece o mecanismo de notificação externa desejado no MySQL ([09:09] Diego). Worker junto à API foi rejeitado pelo acoplamento ao reinício dela ([09:11] Diego). Múltiplos workers, particionamento e lock para escala foram adiados ([09:13] Diego).

## Consequências

**ADR-005-CONS.** Positivas: operação simples e ciclo de vida independente da API. Negativas: processo adicional, carga periódica no banco e capacidade limitada. Trade-off: simplicidade agora em troca de latência de detecção e revisão futura de escala. Os 2s são o intervalo nominal de polling, não limite de latência ponta a ponta: fila e HTTP também consomem tempo. A fala de [09:10] Larissa deve ser lida nesse contexto.
