# Prompts por sprint — MVP enxuto (colar no Antigravity, um por vez)

Regras para todos: leia `docs/mvp-enxuto/arquitetura.md` e `AGENTS.md` antes de codar;
TypeScript em tudo; textos da interface em pt-BR; não invente funcionalidades fora do sprint;
ao final, liste os comandos para rodar e testar; faça commit ao concluir.

## Sprint A — Base + conta + Hoje + tarefas
"Configure o monorepo do MVP enxuto: apps/web (React+TS+Vite+Tailwind) e apps/api
(Node+Express+TS+Prisma) usando o docker-compose.yml da raiz para o PostgreSQL.
Crie o schema Prisma com User e Task conforme docs/mvp-enxuto/arquitetura.md, rode a
primeira migration e implemente: cadastro, login com JWT, tela Hoje (meta 1h30, próximo
passo, tarefas do dia) e CRUD de tarefas por área. Deixe .env.example nas duas apps e
um passo a passo de como rodar tudo do zero no README."

## Sprint B — Conteúdos + timer + fim de sessão
"Adicione StudyModule, Lesson e StudySession ao schema (migration nova). Seed com os
módulos 1-7 do FullStack PRO + Git básico e aulas de exemplo no módulo 1. Implemente
Plano de estudos, Detalhe do módulo com checklist assistir/praticar/entregar por aula,
Timer de foco (blocos de 25 min) e tela de fim de sessão salvando minutos + nota.
A tela Hoje deve refletir os minutos estudados no dia."

## Sprint C — Rotina + diário + sua semana
"Adicione RoutineBlock e DiaryEntry (migration nova). Implemente Rotina semanal
(blocos por dia da semana), Diário (um registro por dia, editável) e Sua semana
(horas estudadas vs meta, sequência de dias, aulas/commits/tarefas). Finalize com
Configurações (meta diária e lembrete) e revise o README com prints e instruções."

## Se der erro
Cole o erro inteiro no Antigravity pedindo a causa raiz antes da correção.
Erros esperados e simples: Docker Desktop fechado (banco não sobe), porta 5432/3333/5173
ocupada, .env faltando, migration pendente (`npx prisma migrate dev`).
