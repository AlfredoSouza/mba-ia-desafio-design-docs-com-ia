# ADR-003 — HMAC-SHA256 e rotação de secret

## Status

Aceita em [09:22] Sofia. Protocolo de convivência das assinaturas na rotação requer detalhamento.

## Contexto

**ADR-003-CTX.** O receptor precisa verificar origem e integridade de dados que atravessam o limite da infraestrutura ([09:19] Sofia).

## Decisão

**ADR-003-DEC.** Assinar o corpo com HMAC-SHA256, usar uma secret por endpoint e permitir rotação com convivência da antiga durante 24h. Transmitir a assinatura em `X-Signature` ([09:20] Sofia; [09:21] Sofia; [09:22] Sofia). URL HTTPS é validação obrigatória, detalhada no FDD ([09:23] Sofia).

## Alternativas Consideradas

**ADR-003-ALT.** Secret global foi explicitamente rejeitada: um vazamento comprometeria todos os clientes ([09:21] Sofia). A reunião não discutiu algoritmos concorrentes; não atribuímos a ela uma escolha entre HMAC e OAuth ou mTLS.

## Consequências

**ADR-003-CONS.** Positivas: verificação do corpo e isolamento de secrets entre endpoints. Negativas: ambas as partes precisam coordenar rotação e proteger material compartilhado; durante 24h a chave antiga continua utilizável. Trade-off: migração gradual em troca de uma janela maior de validade. Algoritmo de geração, armazenamento, codificação da assinatura e transmissão de assinaturas durante a convivência não foram fechados. Devem integrar a revisão de Sofia, reservada por pelo menos dois dias úteis ([09:46] Sofia).
