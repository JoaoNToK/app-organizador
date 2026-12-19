# Arquitetura — App Organizador (MVP enxuto)

## Visão geral
Monorepo simples, dois apps:
- `apps/web` — React + TypeScript + Vite + Tailwind CSS (interface, 13 telas)
- `apps/api` — Node.js + Express + TypeScript (API REST)
- Banco: **PostgreSQL** acessado via **Prisma ORM**
- Autenticação: JWT (e-mail + senha com hash bcrypt)

```
[React/Vite] --HTTP/JSON--> [Express API] --Prisma--> [PostgreSQL no Docker]
```

## Por que PostgreSQL
- Relacional: usuário tem tarefas, sessões, módulos e registros de diário — relações claras com chave estrangeira.
- É o banco do plano FullStack PRO (mês 5: Node + PostgreSQL + Prisma), então o app vira treino direto do curso.
- Grátis, robusto e o mesmo em desenvolvimento e produção (Neon/Railway/Supabase depois).

## Para que serve o Docker neste projeto
O Docker roda o PostgreSQL dentro de um **contêiner**: um ambiente isolado e descartável na sua máquina.
- Você **não instala** PostgreSQL no Windows (sem instalador, sem serviço rodando pra sempre, sem conflito de versão).
- Um comando sobe o banco idêntico ao de qualquer outra máquina: `docker compose up -d`
- Um comando apaga tudo e recomeça limpo: `docker compose down -v`
- A versão do banco fica fixada no `docker-compose.yml` (ex.: postgres:16), então "na minha máquina funciona" deixa de ser problema.
- Só o banco roda no Docker no MVP. Web e API rodam direto no seu PC (`npm run dev`), que é mais simples de depurar enquanto aprende.

Pré-requisito único: instalar o **Docker Desktop** no Windows e deixar ele aberto ao desenvolver.

## Modelo de dados (MVP)
- `User` — id, name, email (único), passwordHash, dailyGoalMinutes (padrão 90), createdAt
- `Task` — id, userId, title, area (estudos|trabalho|pessoal|financeiro), dueDate, done, createdAt
- `StudyModule` — id, userId, title, order, estimatedMinutes
- `Lesson` — id, moduleId, title, order, watched, practiced, delivered
- `StudySession` — id, userId, moduleId?, startedAt, minutes, note
- `RoutineBlock` — id, userId, weekday (0-6), title, startTime, endTime
- `DiaryEntry` — id, userId, date (única por usuário), content

Regras: toda consulta filtra por `userId` do token; senha nunca em texto puro; `DATABASE_URL` só no `.env` (nunca no Git).

## Portas e variáveis
- Web: http://localhost:5173 · API: http://localhost:3333 · Postgres: localhost:5432
- `apps/api/.env`: DATABASE_URL, JWT_SECRET, PORT=3333
- `apps/web/.env`: VITE_API_URL=http://localhost:3333
