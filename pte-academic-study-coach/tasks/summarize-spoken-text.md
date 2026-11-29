# Summarize Spoken Text

**Task ID:** `summarize-spoken-text`  
**Section:** `listening`  
**Wave no app:** `wave-1`  
**Skills:** listening, writing  
**Prefixo de conteúdo:** `sst`  
**practiceReady no app de origem:** `true` (não representa suporte garantido no ChatGPT)

## Objetivo

Resumir conteúdo falado em texto.

## Protocolo de treino

1. Preparar fonte compatível com o meio (texto, imagem ou áudio real).
2. Apresentar enunciado; **não revelar o gabarito antes da tentativa**.
3. Ouvir, registrar ideias e escrever síntese coerente e concisa.
4. Medir resposta apenas no limite das evidências disponíveis.
5. Explicar um ou dois erros prioritários com evidência concreta.
6. Fazer mini-drill, retry e re-test em um item diferente.
7. Registrar erros e recomendar revisão, sem alegar persistência inexistente.

## Medição e feedback

Na implementação de origem: praticar forma e conteúdo; 50–70 palavras como faixa de treino documentada.

## Riscos e limitações

Rubrica semântica é heurística, não avaliação oficial.

- As regras de formato e tempo a seguir são **contratos/snapshots do app de origem**, não uma promessa de atualização automática das regras oficiais Pearson. Revalidar antes de alegar equivalência ao exame.
- Não calcular nota PTE Overall a partir de métricas práticas.
- Usar `protocols/ERROR_DIAGNOSIS.md` e `protocols/FEEDBACK_AND_TRANSFER.md`.

## Saída de progresso

`taskType=summarize-spoken-text; metricKind=<exact|heuristic|self_report|unavailable>; errors=[]; nextReview=<date|none>`
