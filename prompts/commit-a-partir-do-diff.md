---
title: Mensagem de commit a partir do diff
description: Gera uma mensagem de commit no padrão Conventional Commits explicando o porquê, não só o quê.
tags: [código, git, escrita]
added: 2026-12-11
---
Escreva uma mensagem de commit para o diff abaixo.

Formato:
- Primeira linha no padrão Conventional Commits (feat, fix, refactor, docs, chore, test, perf), no imperativo, com no máximo 72 caracteres.
- Linha em branco.
- Corpo curto (2 a 5 linhas) explicando POR QUE a mudança foi feita e qualquer efeito colateral relevante. Não liste arquivo por arquivo.
- Se o diff mistura mudanças sem relação entre si, avise e sugira como dividir em commits separados.

Idioma da mensagem: [português / inglês]

```diff
[COLE A SAÍDA DE git diff --staged]
```
