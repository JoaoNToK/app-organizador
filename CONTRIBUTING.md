# Como contribuir (e como o João trabalha aqui)

## Fluxo

1. Escolha a sprint atual em `docs/sprints/` — uma por vez, na ordem.
2. Crie uma branch: `sprint-01-conta-e-hoje` ou `feat/nome-curto`.
3. Commits pequenos com [conventional commits](https://www.conventionalcommits.org/pt-br/): `feat: tela Hoje com meta e blocos`, `fix: timer pausado não registrava sessão`, `docs: atualiza sprint 2`.
4. Antes do push: lint, typecheck e testes passando; nada de `.env` ou segredo no commit (confira com o GitLens).
5. Merge na `main` ao fechar a sprint, com o critério de pronto da sprint conferido e uso real por pelo menos um dia.

## Regras rápidas

- Interface e documentação em pt-BR.
- Funcionalidade nova só se estiver nos requisitos da sprint atual.
- Dúvida de regra? `docs/requisitos.md` manda; dúvida de layout? As telas do Excalidraw mandam.
