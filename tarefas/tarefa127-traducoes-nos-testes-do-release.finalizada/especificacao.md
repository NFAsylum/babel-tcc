# Tarefa 127 - Traducoes no job de testes da extensao no release

## Fase
6 - Polimento e Deploy

## Objetivo
Fazer o job `Extension Tests` do `release.yml` passar, para que a 1.2.0 possa ser publicada.

## Contexto
O teste de contrato do manifesto que compara o enum de idiomas com o repositorio de traducoes deixou
de ser pulado no PR #185. O `ci.yml` passou a baixar as traducoes no job da extensao, mas o
`release.yml`, que so roda em push de tag, nao. A falha apareceu na primeira tag seguinte (`v1.2.0`).

## Decisao
- O job `vscode-test` baixa o `babel-tcc-translations` e define `BABEL_TCC_TRANSLATIONS_PATH`, como o
  `ci.yml`.
- O teste nao volta a ser pulado: falha de build nao degrada silenciosamente.

## Escopo
- `.github/workflows/release.yml` (job `vscode-test`).

## Fora de escopo
- Reaproveitar os jobs do `ci.yml` via `workflow_call` para evitar nova divergencia.
