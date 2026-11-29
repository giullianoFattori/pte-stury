# Highlight Incorrect Words

**Task ID:** `highlight-incorrect-words`  
**Section:** `listening`  
**Wave no app:** `wave-1`  
**Skills:** listening, reading  
**Prefixo de conteúdo:** `hiw`  
**practiceReady no app de origem:** `true` (não representa suporte garantido no ChatGPT)

## Objetivo

Identificar divergências entre áudio e texto na tela.

## Protocolo de treino

1. Preparar fonte compatível com o meio (texto, imagem ou áudio real).
2. Apresentar enunciado; **não revelar o gabarito antes da tentativa**.
3. Comparar cada palavra ouvida com o texto e marcar somente as divergentes.
4. Medir resposta apenas no limite das evidências disponíveis.
5. Explicar um ou dois erros prioritários com evidência concreta.
6. Fazer mini-drill, retry e re-test em um item diferente.
7. Registrar erros e recomendar revisão, sem alegar persistência inexistente.

## Medição e feedback

Na implementação de origem: +1 seleção correta, −1 seleção incorreta, piso 0.

## Riscos e limitações

Exige áudio de boa qualidade e texto sincronizado.

- As regras de formato e tempo a seguir são **contratos/snapshots do app de origem**, não uma promessa de atualização automática das regras oficiais Pearson. Revalidar antes de alegar equivalência ao exame.
- Não calcular nota PTE Overall a partir de métricas práticas.
- Usar `protocols/ERROR_DIAGNOSIS.md` e `protocols/FEEDBACK_AND_TRANSFER.md`.

## Saída de progresso

`taskType=highlight-incorrect-words; metricKind=<exact|heuristic|self_report|unavailable>; errors=[]; nextReview=<date|none>`
