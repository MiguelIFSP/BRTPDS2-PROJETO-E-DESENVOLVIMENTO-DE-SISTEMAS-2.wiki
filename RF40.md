```text
Incremento: 1
Escopo: RF38 a RF43
Responsável(eis): Cauê Watanabe de Campos
Fontes: sistema/better-meet/src/app/(tabs)/mais/status.tsx; sistema/monitoring-better-meet/src/services/statusCheckService.ts; sistema/monitoring-better-meet/src/schemas/statusSchema.ts
```

# RF40 — Consultar o histórico de um subsistema

## Função

Ver o dia a dia de um subsistema, com os dias vazios incluídos.

## Descrição

Depois do status atual, a tela pede 30 dias de cada subsistema que veio na lista. O painel pede os mesmos 30 dias. Cada dia mostra quantidade, percentual operacional, último status e pior status.

## Entradas

| Campo | Origem | Tipo | Obrigatório | Validação |
|---|---|---|---|---|
| `Authorization` | Sessão | Bearer | Sim | `requireAuth` |
| `subSystemId` | Rota | inteiro | Sim | `parseId`, maior que zero |
| `days` | Query | inteiro | Não | De 1 a 90. Sem valor, 7. A tela envia 30 |

## Origem

`StatusScreen.loadStatus` e a carga do painel.

## Saída

| Situação | HTTP | Tela |
|---|---|---|
| Subsistema existe | `200` | Uma barra por dia |
| Dia sem checagem | `200` | `UNKNOWN`. Texto: "Não houve checagem de status nesse dia." |
| Id inválido | `400` | "Identificador do subsistema inválido." |
| Inexistente | `404` | "Sub-sistema não encontrado." |
| `days` inválido | `400` | "days deve ser um número inteiro de 1 a 90." |
| Falha na carga | — | "Não foi possível carregar o histórico." |

O pior status segue a ordem `DOWN`, `ERROR`, `MAINTENANCE`, `UNKNOWN`, `OPERATIONAL`.

## Destino

Nenhuma tabela.

## Ação

1. `getSubSystemHistory` envia `GET /api/status/:subSystemId/history?days=30`.
2. `getHistory` abre o intervalo em `America/Sao_Paulo`, do primeiro dia até o fim de hoje.
3. Monta um item para cada dia, mesmo sem checagem.

## Pré-condição

A pessoa está autenticada e o subsistema existe.

## Pós-condição

A linha do tempo está na tela.

## Efeitos colaterais

Nenhum.

# Rastreabilidade

| Requisito | Tela | Rota | Diagrama |
|---|---|---|---|
| RF40 | `StatusScreen` | `GET /api/status/:subSystemId/history` | DS-Consultar-Historico-Status |
