```text
Incremento: 2
Escopo: RF28 a RF34
Responsável(eis): Cauê Watanabe de Campos
Fontes: sistema/better-meet/src/app/(tabs)/(reunioes)/index.tsx; sistema/better-meet/src/schemas/reuniaoSchema.ts; sistema/api/src/schemas/reuniaoSchema.ts; sistema/api/src/services/reuniaoService.ts
```

# RF30 — Criar reunião

## Função

Gravar uma reunião agendada numa comissão de que a pessoa participa.

## Descrição

**Adicionar reunião** abre **Nova reunião**. Os passos são título e comissão; data, hora e local; pauta e descrição. No primeiro passo também dá para convidar membros da comissão. Eles só participam depois de aceitar. **Salvar reunião** grava.

## Entradas

| Campo | Origem | Tipo | Obrigatório | Validação |
|---|---|---|---|---|
| `Authorization` | Sessão | Bearer ou cookie | Sim | `requireAuth` |
| `comissaoId` | Comissão escolhida | inteiro | Sim | Comissão existente |
| `titulo` | Campo | texto | Sim | `trim`, até 80 |
| `pauta` | Campo | texto | Sim | `trim`, até 1000 |
| `descricao` | Campo | texto | Não | `trim`, até 2000 |
| `local` | Campo | texto | Sim | `trim`, até 500. Endereço, link ou os dois |
| `data` | Seletor | `AAAA-MM-DD` | Sim | Data existente |
| `horaInicio` | Seletor | `HH:mm` | Sim | Anterior a `horaFim` e não no passado |
| `horaFim` | Seletor | `HH:mm` | Sim | Depois do início e não no passado |
| `convidados` | Seleção | ids | Não | Únicos, membros da comissão, sem o criador |

## Origem

`ReunioesScreen.handleSaveMeeting`. O botão **Adicionar reunião** abre o formulário.

## Saída

| Situação | HTTP | Tela |
|---|---|---|
| Dados válidos | `201` | "Reunião criada com sucesso." |
| Sem comissão na tela | sem HTTP | "Você precisa participar de uma comissão para criar reuniões." |
| Título vazio | sem HTTP | "O título da reunião é obrigatório." |
| Título acima de 80 | sem HTTP | "O título da reunião deve ter no máximo 80 caracteres." |
| Pauta vazia | sem HTTP | "A pauta da reunião é obrigatória." |
| Local vazio | sem HTTP | "Informe o local ou o link da reunião." |
| Fim antes do início | sem HTTP | "O horário final deve ser posterior ao horário inicial." |
| Início no passado | sem HTTP | "O início da reunião não pode ser no passado." |
| Fim no passado | sem HTTP | "O término da reunião não pode ser no passado." |
| Fora da equipe | `403` | "Você não é membro desta comissão." |
| Organização não aceita | `409` | "A organização da comissão ainda não foi aprovada." |
| Criador convidado | `400` | "O criador não precisa receber convite." |
| Convidado de fora | `400` | "Todos os convidados precisam participar da comissão." |
| Falha | — | "Não foi possível criar a reunião." |

## Destino

`Reuniao` com `status` `AGENDADA`, `criadoPorUserId` e `codigoPresenca`. Cada convidado vira `ConviteReuniao` `PENDENTE`.

## Ação

1. O app valida com `reuniaoSchema`.
2. `create` envia `POST /api/reunioes`.
3. A API confere a equipe e a organização e grava a reunião e os convites.

## Pré-condição

A pessoa está autenticada e é membro de uma comissão cuja organização está `ACEITA`.

## Pós-condição

A reunião aparece na lista. Os convidados recebem o e-mail.

## Efeitos colaterais

`sendConvites` manda o e-mail em segundo plano. Não há aviso dentro do app nesta gravação.

# Rastreabilidade

| Requisito | Tela | Rota | Diagrama |
|---|---|---|---|
| RF30 | `ReunioesScreen` | `POST /api/reunioes` | DS-Criar-Reuniao |
