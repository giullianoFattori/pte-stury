# PR #2 — Guia de revisão

A primeira PR (arquitetura principal, 14 arquivos) foi incorporada ao `master`.

Esta PR agrega:
- 22 fichas individuais em `tasks/*.md`, além do índice de apoio;
- documentação de prioridades e habilidades transversais;
- progressão adaptativa **metodológica**, feedback e política de áudio;
- templates de progresso e comandos prontos;
- QA e consistência;
- exemplo fictício e instruções de setup.

## Revisão prioritária
1. Em `tasks/`, verificar se cada tarefa é tratada de maneira própria.
2. Validar que todas as tarefas Listening exigem **áudio real** para simulação fiel.
3. Validar limites de scoring e ausência de notas Pearson inventadas.
4. Checar progressão, registro e review sem falsa persistência.
5. Conferir que a PR altera **somente** `pte-academic-study-coach/`.

## Limites
Os 83 documentos históricos e blueprints completos do ZIP original não estão sendo importados nesta PR. Reservados para a próxima etapa, preferencialmente já no repositório independente.

Esta PR não contém mídia e **não altera o app React**.