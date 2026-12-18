# AGENTS.md — App Organizador

Regras permanentes para qualquer agente de IA (Google Antigravity, Claude Code, etc.) trabalhando neste repositório. Leia antes de qualquer tarefa.

## O projeto

Organizador completo de estudos, rotina, tarefas, planejamento de estudos e projetos. Autor: João Batista Xavier Neto, estudante de ADS aprendendo programação — o código precisa ser legível e explicável para ele. Documentos-fonte: `docs/requisitos.md` (regras) e `docs/telas/app-organizador-telas.excalidraw` (layout e textos). Se tela e documento conflitarem, avise antes de decidir.

## Stack

- Front-end: React + TypeScript (Vite) + Tailwind CSS, em `apps/web`
- Back-end: Node.js + Express, API REST em JSON, em `apps/api`
- Banco: PostgreSQL + Prisma
- Deploy: Vercel (front), Railway/Render (API e banco)
- Textos da interface e comentários em português (pt-BR)

## Fluxo de trabalho — inegociável

1. **Uma sprint por vez, na ordem** (`docs/sprints/sprint-01.md` … `sprint-11.md`). Nunca antecipe funcionalidades de sprints futuras, mesmo que pareçam fáceis. MVP = Sprints 1–6.
2. Antes de codar cada sprint, apresente um **plano curto**: o que será feito, arquivos criados/alterados e como testar. Só code após o João aprovar.
3. Nada de funcionalidade inventada: se não está nos requisitos nem foi pedido, não entra. Sentiu falta de algo? Pergunte.
4. Ao terminar, entregue: o que foi feito, como rodar, como testar cada tela (incluindo vazio, erro e carregando) e o que ficou de fora de propósito.
5. Explique decisões importantes em português simples, sem tratar o João como iniciante absoluto.

## Padrões de código

- TypeScript estrito; sem `any` sem justificativa comentada.
- Componentes pequenos e nomeados pelo que fazem; lógica de negócio fora do JSX quando crescer.
- API: rotas por recurso, validação de entrada, erros em pt-BR sem detalhes internos, dados sempre filtrados pelo usuário autenticado.
- Senhas com bcrypt/argon2; nunca logar senha, token ou dado pessoal.
- Testes para regras de negócio e fluxos críticos da sprint; rode lint, typecheck e testes antes de dizer que terminou.

## Git

- Conventional commits em pt-BR ou inglês curto: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `test:`.
- Commits pequenos e frequentes; uma branch por sprint/feature (`sprint-01-conta-e-hoje`, `feat/timer`), merge na `main` ao fechar a sprint.
- **Nunca commite segredos**: `.env`, tokens, senhas e chaves ficam fora do Git (veja `.gitignore` e `.env.example`).
- Nunca reescreva histórico publicado nem force-push sem o João pedir explicitamente.

## Segurança e privacidade (LGPD)

- Cada usuário só enxerga os próprios dados.
- Colete o mínimo de dados pessoais; exportação e exclusão de conta estão previstas na Sprint 9.
- Nada de analytics/trackers de terceiros sem aprovação do João.
