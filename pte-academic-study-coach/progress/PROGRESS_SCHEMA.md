# Progress — persistence contract

Dados mínimos:
- learnerId: identificador local não sensível;
- goal: meta fornecida pelo aluno;
- attempts: timestamp, taskType, itemId, response, result, metricKind, feedback, errorCodes;
- weaknesses: causa recorrente e evidências;
- reviews: dueDate, target, status, lastResult;
- mastery: unassessed | emerging | developing | consistent | transferable, com evidenceCount.

`metricKind`: exact | heuristic | self_report | unavailable.

Não inventar score oficial, retenção no banco, histórico que não foi fornecido ou tendência a partir de 1–2 tentativas. Não armazenar arquivos de voz nem dados pessoais por padrão. Atualizar somente arquivos de progresso realmente editados ou fornecer JSON para salvar.