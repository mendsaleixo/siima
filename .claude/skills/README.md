# Skills do projeto

Skills reutilizáveis específicas deste projeto (convenções, fluxos, integrações
próprias do Instituto Mamíferos Aquáticos) vivem aqui, versionadas com o
código para que todo o time — e qualquer sessão do Claude Code neste repo —
tenha acesso automaticamente.

## Estrutura

```
.claude/skills/
  <nome-da-skill>/
    SKILL.md              # obrigatório
    arquivo-de-apoio.*     # opcional, só se necessário
```

## Quando criar uma skill aqui (vs. em outro lugar)

- **Aqui (`.claude/skills/`)**: técnica ou convenção específica *deste*
  projeto (ex.: "como rodar migrations do Prisma neste monorepo", "padrão de
  resposta de erro da API").
- **`~/.claude/skills/`** (pessoal, fora do repo): técnica genérica que você
  reusaria em qualquer projeto — não é específica deste código.
- **`docs/superpowers/specs/` e `docs/superpowers/plans/`**: não são skills.
  São artefatos de uma feature específica (spec de design, plano de
  implementação) gerados pelas skills `brainstorming` e `writing-plans` do
  plugin superpowers — ficam fora desta pasta para não misturar "conhecimento
  reutilizável" com "histórico de uma tarefa".

## SKILL.md mínimo

```markdown
---
name: nome-da-skill
description: Use when <condição específica que dispara o uso>
---

# Nome da Skill

## Overview
O que é, em 1-2 frases.

## When to Use
Sintomas/situações concretas.

## Quick Reference
Passos ou tabela de referência rápida.
```

Ver a skill `superpowers:writing-skills` para o guia completo de como
escrever e testar uma skill antes de publicar.
