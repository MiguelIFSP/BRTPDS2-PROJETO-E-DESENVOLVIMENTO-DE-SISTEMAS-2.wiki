```text
Incremento: 2
Escopo: RF28 a RF34
Responsável(eis): Cauê Watanabe de Campos
Fontes: sistema/better-meet/src/app/(tabs)/(reunioes)/reuniao/[id].tsx; sistema/api/src/services/reuniaoService.ts
```

# RF29 — Consultar uma reunião

## Função

Abrir os dados e os participantes de uma reunião.

## Descrição

O toque no card abre a reunião. A aba **Dados** mostra quando, comissão, local, pauta e descrição. A aba **Participantes** lista quem criou a reunião e quem aceitou o convite. Ata, votação, lista de presença e histórico ficam nos blocos deles.

## Entradas

| Campo | Origem | Tipo | Obrigatório | Validação |
|---|---|---|---|---|
| `Authorization` | Sessão | Bearer ou cookie | Sim | `requireAuth` |
| `id` | Rota | inteiro | Sim | `parseId`, maior que zero |

## Origem

`ReuniaoDetalheScreen`, ao abrir `/reuniao/[id]`.

## Saída

| Situação | HTTP | Tela |
|---|---|---|
| Pode ver | `200` | Título, status e as abas **Dados** e **Participantes** |
| Id inválido na tela | sem HTTP | "Reunião não encontrada." |
| Id inválido na API | `400` | "Identificador da reunião inválido." |
| Inexistente | `404` | "Reunião não encontrada." |
| Sem acesso | `403` | "Você não pode ver esta reunião." |
| Falha na carga | — | "Não foi possível carregar a reunião." |

## Destino

Nenhuma tabela.

## Ação

1. `getById` envia `GET /api/reunioes/:id`.
2. Entram o criador, quem aceitou o convite e quem `podeGerirReuniao` libera.
3. A tela mostra os dados.

## Pré-condição

A reunião existe e a pessoa pode vê-la.

## Pós-condição

Os dados estão na tela.

## Efeitos colaterais

Nenhum.

# Rastreabilidade

| Requisito | Tela | Rota | Diagrama |
|---|---|---|---|
| RF29 | `ReuniaoDetalheScreen` | `GET /api/reunioes/:id` | DS-Consultar-Reuniao |
