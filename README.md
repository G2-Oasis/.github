# .github

Arquivos comuns da organização G2-Oasis: modelos de issue e de PR, e os workflows reutilizáveis da esteira única (EP04 do plano da base de SaaS).

Este repositório é **público**. Nada de segredo aqui, nem de exemplo.

## Workflows reutilizáveis

Cada componente chama o que precisa a partir dos próprios workflows, com `secrets: inherit` para os tokens que o repositório já tem (`GH_TOKEN`, `NPM_PKG_TOKEN`).

| Workflow | O que faz | Reprova quando |
| --- | --- | --- |
| `go-ci.yml` | gofmt, go vet, golangci-lint (gosec e depguard), `go test -race` contra PostgreSQL de verdade, cobertura do código novo | Qualquer passo falha; no PR, o lint cobra só o que o PR acrescentou |
| `front-ci.yml` | `npm ci` com o token do GitHub Packages, `npm run validate`, Playwright de fumaça (opcional) | Qualquer passo falha |
| `python-ci.yml` | ruff, mypy (no PR, só o que mudou), pytest com a guarda de que a suíte rodou | Qualquer passo falha, ou menos testes passando que o mínimo |
| `deps-scan.yml` | govulncheck (Go), npm audit (Node), Trivy (Python) | Falha conhecida Alta ou Crítica; no Go, falha que o código chama |
| `image-scan.yml` | Monta a imagem sem publicar e passa o Trivy | Falha Crítica com correção publicada |
| `redis-import-check.yml` | Recusa o cliente do Redis fora do pkg-utils (R34) | Import de go-redis, redis-py ou ioredis |

Todos aceitam `modo-aviso: true`: os passos rodam e mostram o problema, mas não reprovam. É o modo da migração dos componentes (EP04-H2). Ao sair dele, o check vira obrigatório na proteção da `develop` e da `main`.

As ferramentas têm versão fixa e são conferidas pelo SHA-256 antes de rodar; as actions são fixadas pelo commit, com a tag no comentário.

### Exemplo: componente em Go

```yaml
name: esteira

on:
  pull_request:
  push:
    branches: [develop, main]

permissions:
  contents: read

jobs:
  go:
    uses: G2-Oasis/.github/.github/workflows/go-ci.yml@main
    with:
      variaveis-dsn: TMFC028_TEST_DSN
    secrets: inherit

  deps:
    uses: G2-Oasis/.github/.github/workflows/deps-scan.yml@main
    secrets: inherit

  redis:
    uses: G2-Oasis/.github/.github/workflows/redis-import-check.yml@main
    secrets: inherit

  imagem:
    uses: G2-Oasis/.github/.github/workflows/image-scan.yml@main
    with:
      passar-gh-token: true
    secrets: inherit
```

### Exemplo: front

```yaml
jobs:
  front:
    uses: G2-Oasis/.github/.github/workflows/front-ci.yml@main
    with:
      comando-fumaca: npx playwright test --grep @fumaca
    secrets: inherit
```

### Exemplo: serviço em Python

```yaml
jobs:
  python:
    uses: G2-Oasis/.github/.github/workflows/python-ci.yml@main
    with:
      argumentos-sync: --all-packages --frozen
      argumentos-pytest: tests/local/
      minimo-de-testes: 1500
```

As entradas de cada workflow estão descritas no cabeçalho e no bloco `workflow_call` do próprio arquivo.

## Calendário do modo aviso

Cada verificação entra em modo aviso (`modo-aviso: true`) quando o repositório passa a chamá-la. Na data abaixo, o repositório tira o `modo-aviso` e o check vira obrigatório na proteção da `develop` e da `main` (EP04-H2-T6). Datas tiradas das sprints do plano da base de SaaS.

| Verificação | Em aviso a partir de | Bloqueia a partir de |
| --- | --- | --- |
| `go-ci` | Piloto no TMFC028 na S3 (21/12/2026); demais na S4 (04/01/2027) | 01/02/2027 (S6) |
| `front-ci` | S4 (04/01/2027) | 01/02/2027 (S6) |
| `python-ci` | S4 (04/01/2027) | 01/02/2027 (S6) |
| `deps-scan` | Piloto na S3; demais na S4 | 01/02/2027 (S6) |
| `image-scan` | Piloto na S3; demais na S4 | 01/02/2027 (S6) |
| `redis-import-check` (R34) | S4 (04/01/2027) | 18/01/2027 (duas semanas de aviso) |
| `isolation` | Ainda não criado (depende do cache com cliente, EP08) | A definir quando for criado |
| `contract-diff` | Ainda não criado (depende da lista de consumidores, EP12); ligado na S6 | Depois do 1º cliente em Produção |
| `manifest-check` | Ainda não criado (depende do modelo do manifesto, EP12) | A definir quando for criado |
| `deploy` | Ainda não criado (depende dos espaços, EP05) | Não tem modo aviso: é a publicação |

Repositório que não conseguir sair do aviso na data abre uma issue com o motivo e a nova data; o check segue em aviso só nele.
