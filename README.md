# prompts

Coleção pessoal de prompts úteis, publicada em https://prompts.viniciusingracio.tech.

Site estático em [Astro](https://astro.build), com busca e filtro por tags, deploy automático no GitHub Pages a cada push na `main`.

## Adicionar um prompt

Crie um arquivo `.md` em `prompts/`. O nome do arquivo vira a URL (`prompts/meu-prompt.md` → `/p/meu-prompt/`).

```markdown
---
title: Título curto
description: Uma frase dizendo para que serve.
tags: [código, escrita]
source: Nome do autor ou site   # omita se for seu (vira "original")
sourceUrl: https://link-da-fonte  # opcional
added: 2026-12-11
---
O texto do prompt vai aqui, exatamente como deve ser copiado.
Use [MARCADORES] onde algo precisa ser preenchido.
```

O corpo do arquivo é copiado como está pelo botão "Copiar", então não precisa de formatação especial.

## Rodar localmente

```bash
npm install
npm run dev
```

## Deploy

O workflow `.github/workflows/deploy.yml` faz o build e publica no GitHub Pages. O domínio vem de `public/CNAME`.
