# App Organizador

Organizador completo de **estudos, rotina, tarefas, planejamento de estudos e projetos** — o segundo cérebro do João: plano de estudos visível, timer de foco, diário de bordo, tarefas, hábitos, calendário, projetos e revisão espaçada, tudo num lugar só.

> **Status:** em planejamento — Sprint 1 a iniciar. Este repositório já nasce configurado (regras para o Google Antigravity, documentação, telas e prompts por sprint); o código é construído sprint a sprint, aprendendo no caminho.

## Stack

- **Front-end:** React + TypeScript (Vite) + Tailwind CSS — `apps/web`
- **Back-end:** Node.js + Express (API REST em JSON) — `apps/api`
- **Banco:** PostgreSQL + Prisma
- **Deploy:** Vercel (front) e Railway/Render (API + banco)
- **Versionamento:** Git + GitHub, com GitLens no editor

## Como rodar (quando houver código)

A partir da Sprint 1:

```bash
# front-end
cd apps/web && npm install && npm run dev
# back-end (outro terminal)
cd apps/api && npm install && npm run dev
```

Copie `.env.example` para `.env` e preencha os valores locais (nunca commite o `.env`).

## Mapa de sprints

**MVP = Sprints 1–6 (56 telas).** Depois do MVP: Sprints 7–11 (48 telas). Total: 104 telas.

| Sprint | Tema | Fase | Telas | Entrega |
|---|---|---|---|---|
| 1 | Conta e Hoje | **MVP** | 12 | Boas-vindas, login/cadastro, onboarding, tela Hoje com meta e blocos, sessão manual |
| 2 | Timer e sessões | **MVP** | 6 | Timer de foco completo com registro automático de sessão |
| 3 | Plano de estudos / Mapa | **MVP** | 8 | Trilha com fases, tópicos, assistir→praticar→entregar, já sei isso, anotações |
| 4 | Diário e Histórico | **MVP** | 10 | Diário de bordo e histórico com streak, meta semanal e gráfico |
| 5 | Tarefas e Caixa de entrada | **MVP** | 11 | Tarefas por área/prioridade/prazo, caixa de entrada rápida e próximo passo |
| 6 | Projetos e Configurações básicas | **MVP** | 9 | Projetos por fase com links e configurações de meta/fuso — fecha o MVP |
| 7 | Hábitos e Calendário | v1 | 9 | Hábitos com streak e calendário semanal em blocos |
| 8 | Kanban e Metas | v1 | 9 | Quadro Kanban por projeto e metas com prazo |
| 9 | Conta avançada e compartilhamento | v1 | 14 | Recuperar senha, perfil, LGPD, exportar/excluir, tema, página pública e convites |
| 10 | Diferenciais | v2 | 10 | Revisão espaçada, relatório/planejamento da semana, gamificação e lembretes |
| 11 | Estados do sistema | geral | 6 | Carregamento, erros, offline, sessão expirada e feedback em todas as telas |

Regra de ouro: **uma sprint por vez, na ordem — a próxima só começa quando a anterior estiver funcionando e em uso real.**

## Documentação

- [Requisitos (resumo em Markdown)](docs/requisitos.md) · [Documento completo v2 (.docx)](docs/requisitos-app-organizador-v2.docx)
- [Telas no Excalidraw (104 telas)](docs/telas/README.md)
- [Sprints e prompts prontos](docs/sprints/) — um arquivo por sprint, com prompt para colar no Antigravity
- [Regras para agentes de IA](AGENTS.md) · [Como contribuir](CONTRIBUTING.md)

## Autor

João Batista Xavier Neto — estudante de Análise e Desenvolvimento de Sistemas, construindo este app como projeto real de portfólio.

## Licença

[MIT](LICENSE)
