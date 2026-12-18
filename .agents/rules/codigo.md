---
trigger: glob
globs: "**/*.{ts,tsx,js,jsx}"
description: Padrões de código TypeScript/React/Node do projeto
---

# Padrões de código

- TypeScript estrito; evite `any`.
- Componentes React pequenos, props tipadas, textos em pt-BR fiéis às telas do Excalidraw.
- API Express: validação de entrada, erros em pt-BR sem detalhes internos, filtro por usuário autenticado em toda rota protegida.
- Rode lint, typecheck e testes antes de concluir uma tarefa.
