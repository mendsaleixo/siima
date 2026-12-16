# SIIMA: registro de encalhes de mamíferos marinhos

Projeto de portfólio, de outubro de 2025 a agosto de 2026. A primeira fase, o formulário, teve mentoria técnica do Malvins Studio, com revisão por pull request.

![Formulário de novo registro](docs/prints/formulario-desktop.png)

## O desafio

O Instituto Mamíferos Aquáticos monitora a costa da Bahia e registrava os animais encalhados numa planilha sem padrão. O registro acontece em dois momentos: no campo, pelo celular, com o animal presente, e na base, no computador. Um caso de resgate pode levar semanas para fechar, porque exames e desfecho só saem depois. O objetivo foi trocar a planilha por um formulário padronizado, com os dados num banco.

## Como funciona

1. Em campo, a pessoa abre um novo registro e preenche identificação, triagem e classificação biológica.
2. A classificação é em cascata: escolher a classe filtra as ordens, a ordem filtra as famílias, e assim até a espécie, que traz o nome comum.
3. O registro pode ser salvo incompleto. Avaliação clínica, necropsia, exames e desfecho ficam para depois.
4. Na base, a lista mostra os registros abertos e encerrados, com busca, e cada um pode ser reaberto e completado.

## O que a aplicação tem

- Formulário em sete seções, com selos de "obrigatório pendente" e validação com React Hook Form e Zod
- Campos alinhados à planilha original do instituto, com regras condicionais (por exemplo, a necropsia só se aplica a animal morto)
- Lista de registros com filtro por situação e busca, e tela para reabrir e completar um registro
- API REST em NestJS (listar, consultar, criar e atualizar) com testes unitários das regras em Jest
- Banco PostgreSQL no Supabase, acessado pelo Prisma, com migrations
- Monorepo com npm workspaces: front, API e pacotes compartilhados de schemas e banco

## Habilidades

React · Next.js · TypeScript · React Hook Form · Zod · Tailwind CSS e Radix UI · NestJS · API REST · Prisma · PostgreSQL · Monorepo com npm workspaces · Jest · Git e pull requests

## Etapas

| Período | O que foi feito |
|---|---|
| out a nov/2025 | Formulário em sete seções, classificação em cascata e campos alinhados à planilha, com mentoria e revisão por pull request |
| ago/2026 | Persistência com Prisma e Supabase, e ciclo de vida do registro: salvar incompleto, listar, reabrir e completar |
| ago/2026 | Migração para monorepo, com a API em NestJS e os schemas num pacote compartilhado |

Mais prints: [todas as seções do formulário](docs/prints/formulario-secoes.png) · [no celular](docs/prints/formulario-celular.png)

O desenho de cada etapa está em [`docs/specs`](docs/specs).

Próximo passo: exportar os registros para Excel, para o instituto continuar usando as análises que já faz na planilha.

## Como rodar

```bash
npm install
npm run dev --workspace=@siima/web        # http://localhost:3000
npm run start:dev --workspace=@siima/api  # http://localhost:3001
```

As variáveis de ambiente estão em [`.env.example`](.env.example). A API precisa de um PostgreSQL.

## Decisões

- O registro pode ser salvo incompleto: antes, marcar o animal como morto exigia o responsável pela necropsia e a data do óbito, que só se conhecem na base, e quem estava na praia não conseguia salvar.
- Os schemas Zod ficam num pacote compartilhado, para o formulário e a API validarem com as mesmas regras.
- A taxonomia vem de um arquivo JSON consultado em cascata, não de uma tabela do banco, porque muda pouco e não depende do registro.
- O banco é um PostgreSQL gerenciado no Supabase, em vez de um banco local em Docker.
