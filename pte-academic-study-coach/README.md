# PTE Academic Study Coach — prévia para revisão

Esta pasta contém uma **prévia versionável** da metodologia de estudo PTE preparada a partir de `PTE_Academic_Study_Coach_Architecture_v0.1.0.zip`.

**IMPORTANTE:** esta PR é uma **prévia parcial**, não a importação integral do ZIP original de 140 arquivos. O restante, incluindo as 22 fichas individuais e os 83 documentos históricos, continua no ZIP da conversa e deve ser importado no repositório dedicado em etapa separada.

## Objetivo

Transformar a lógica do app PTE em um tutor reutilizável no ChatGPT: **Attempt → Measure → Diagnose → Explain → Retry → Record error → Schedule review → Re-test → Update mastery**.

## Conteúdo desta prévia

- `SKILL.md`: regras de operação do tutor.
- `chatgpt/PROJECT_INSTRUCTIONS.md`: instruções práticas para ChatGPT Project.
- `knowledge/`: filosofia e limites de avaliação.
- `tasks/TASK_CATALOGUE.md`: inventário de 22 tipos.
- `protocols/`: sessão diária, diagnóstico, revisão.
- `progress/`: contrato para registro honesto.
- `roadmap/ROADMAP.md`: existente x planejado.
- `SOURCE_MANIFEST.json`: origem e limites do snapshot.

**Sem arquivos de áudio, sem TTS, sem dados pessoais e sem alterações ao app React.**

## Estado do app na referência

Fonte: `giullianoFattori/pte-stury`, branch `master`, commit `99370bc8ae2f82434d0f53c971805469bd90e32a`.

22 tipos conhecidos, 18 marcados `practiceReady`, 4 ainda não habilitados, pool Quick WFD/RS/RA. A marcação técnica não garante qualidade humana do áudio.

## Próximo passo

Revisar arquitetura e conteúdo nesta PR; para migração definitiva, extrair o ZIP completo em um novo repositório dedicado. Não fazer merge deste preview como se fosse uma publicação completa.