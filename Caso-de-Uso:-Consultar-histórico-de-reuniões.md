# UC26 — Consultar histórico de reuniões

- **Objetivo:** ver as reuniões em que a presença da pessoa foi registrada, da mais recente para a mais antiga.
- **Atores:** Administrador; Usuário comum.
- **RF relacionado:** RF18. RNF48.
- **Gatilho:** toque no botão do relógio da aba Reuniões; ou a tela do histórico voltar ao foco; ou puxar para atualizar.
- **Entradas:** `Authorization` (`Bearer <JWT>`, obrigatório, `token` do `authStore`). Não há parâmetro de path, query nem corpo.
- **Pré-condições (deste UC):** conta autenticada e existente. Sem `token` no app, a tela não chama a API.
- **Fluxo principal:**
  1. `HistoricoReunioesScreen.loadReunioes` chama `reuniaoService.listMine(token)`.
  2. O app envia `GET /api/reunioes/minhas`. `requireAuth` valida a sessão.
  3. `reuniaoController.listMine` chama `reuniaoService.listMine(userId)`, que executa `prisma.reuniao.findMany` (reuniões criadas pelo usuário ou com convite `ACEITO`).
  4. A API responde `200` com as reuniões e `meuRegistro`.
  5. A tela filtra `meuRegistro != null`, ordena por `data` e `horaInicio` decrescentes e desenha os cards.
- **Fluxos alternativos e erros:** sem token → lista vazia sem chamada. Nenhuma reunião com presença → "Você ainda não participou de nenhuma reunião.". `401` ou `500` e falha de rede → banner de erro. Toque num card → página da reunião.
- **Pós-condições (deste UC):** nenhuma gravação.
- **Relações UML:** só as associações com os dois atores.
- **Rastreabilidade:** `historico.tsx`; `reuniaoService.listMine` (app e API); `Reuniao`, `ReuniaoRegistro`, `ConviteReuniao`; CT-RF18-01 e CT-RF18-05 a CT-RF18-07.

## Auditoria da ficha

| Elipse do diagrama | Ficha | Pré-condições | Pós-condições | Fluxos e erros | Verificado no código |
|---|---|---|---|---|---|
| UC26 — Consultar histórico de reuniões | Ficha acima | Sim | Sim | Sim | Sim |

## Diagrama de casos de uso

![Diagrama de casos de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/images/DCU-Historico-Reunioes.svg)
