```text
Incremento: 2
Escopo: RF27 a RF33
Responsável(eis): Cauê Watanabe de Campos
Fontes: sistema/api/src/routes/reuniaoRoutes.ts; sistema/api/src/services/reuniaoService.ts; sistema/api/src/services/permissaoReuniaoService.ts; sistema/better-meet/src/app/(tabs)/(reunioes)/index.tsx; sistema/better-meet/src/app/(tabs)/(reunioes)/reuniao/[id].tsx
```

Este bloco é a reunião em si: a pessoa vê as que criou ou aceitou, abre uma, cria, edita e exclui. Quem pode gerir convida membros da comissão. O convidado aceita ou recusa. Não é a ata, a votação, a lista de presença nem o histórico.

# Atores

| Ator | Tipo | Generalização | Responsabilidade | Evidência |
|---|---|---|---|---|
| Membro da comissão | Humano | Nenhuma | Vê as reuniões que criou ou aceitou, abre a que pode ver, cria reunião e responde o próprio convite | `listMine`; `assertMembroDaComissao`; `respondInvite` |
| Dono da reunião | Humano | Nenhuma | Quem criou. Edita, exclui e convida | `criadoPorUserId` |
| Administrador | Humano | Nenhuma | Edita, exclui, convida e abre a reunião sem ser participante. Criar exige estar na equipe | `Role.ADMIN` em `podeGerirReuniao`; `create` não trata esse papel |
| Administrador da comissão | Humano | Nenhuma | Papel `ADMINISTRADOR`. Edita, exclui e convida as reuniões da comissão | `PapelComissao.ADMINISTRADOR` |

## Diagrama

![Reuniões](Diagramas/DCU-Reunioes.svg)

# UC27 - Consultar as reuniões

- **Objetivo:** ver as reuniões que a pessoa criou ou cujo convite aceitou.
- **Atores:** Membro da comissão. O Administrador vê as próprias, pela mesma rota.
- **RF relacionado:** RF27.
- **Gatilho:** a aba Reuniões ganha foco.
- **Entradas:** sessão.
- **Pré-condições (deste caso):** conta autenticada.
- **Fluxo principal:**
  1. `loadReunioes` envia `GET /api/reunioes/minhas`.
  2. `listMine` devolve as reuniões criadas pela pessoa ou com convite `ACEITO`, da data e do horário mais próximos para os mais distantes.
  3. A seção **Próximas reuniões** mostra um card por reunião.
- **Fluxos alternativos e erros:** lista vazia: "Você ainda não tem reuniões agendadas." Falha: "Não foi possível carregar as reuniões no momento." Sem sessão, a API responde 401 "Autenticação necessária."
- **Pós-condições (deste caso):** nenhuma gravação.
- **Relações UML:** associação com Membro da comissão.
- **Rastreabilidade:** `reuniaoService.listMine`;

# UC28 - Consultar uma reunião

- **Objetivo:** abrir os dados, a comissão, o local, a pauta e os participantes de uma reunião.
- **Atores:** Membro da comissão, quando criou ou aceitou. Dono, Administrador e Administrador da comissão também, por `podeGerirReuniao`.
- **RF relacionado:** RF28.
- **Gatilho:** toque no card da reunião.
- **Entradas:** id na rota; sessão.
- **Pré-condições (deste caso):** a reunião existe. A pessoa criou, aceitou o convite ou pode gerir.
- **Fluxo principal:**
  1. A tela abre `/reuniao/[id]`.
  2. `getById` envia `GET /api/reunioes/:id`.
  3. A aba **Dados** mostra quando, comissão, local, pauta e descrição. A aba **Participantes** lista quem criou e quem aceitou.
- **Fluxos alternativos e erros:** id inválido na tela: "Reunião não encontrada." Id inválido na API: 400 "Identificador da reunião inválido." Inexistente: 404 "Reunião não encontrada." Quem não participa e não gere: 403 "Você não pode ver esta reunião." Falha na tela: "Não foi possível carregar a reunião."
- **Pós-condições (deste caso):** nenhuma gravação.
- **Relações UML:** associação com Membro da comissão, Dono, Administrador e Administrador da comissão.
- **Rastreabilidade:** `reuniaoService.getById`;

# UC29 - Criar reunião

- **Objetivo:** gravar uma reunião `AGENDADA` numa comissão de que a pessoa participa, e convidar membros se ela escolher.
- **Atores:** Membro da comissão.
- **RF relacionado:** RF29. RNF15. RNF16.
- **Gatilho:** toque em **Adicionar reunião** e, no fim do formulário, em **Salvar reunião**.
- **Entradas:** comissão, título, data, horários, local, pauta, descrição e convidados.
- **Pré-condições (deste caso):** a pessoa é membro de uma comissão cuja organização está `ACEITA`.
- **Fluxo principal:**
  1. O formulário **Nova reunião** segue três passos: título e comissão; data, hora e local; pauta e descrição.
  2. `handleSaveMeeting` envia `POST /api/reunioes`.
  3. `create` grava a reunião `AGENDADA`, o código de presença e um convite `PENDENTE` para cada convidado.
  4. O banner mostra "Reunião criada com sucesso."
- **Fluxos alternativos e erros:** sem comissão na tela, o botão não abre o formulário e mostra "Você precisa participar de uma comissão para criar reuniões." Fora da equipe: 403 "Você não é membro desta comissão." Organização ainda não aceita: 409 "A organização da comissão ainda não foi aprovada." O criador entre os convidados: 400 "O criador não precisa receber convite." Convidado de fora da comissão: 400 "Todos os convidados precisam participar da comissão."
- **Pós-condições (deste caso):** uma `Reuniao` e, se houve convidados novos, linhas em `ConviteReuniao`. O e-mail do convite sai em segundo plano.
- **Relações UML:** associação com Membro da comissão.
- **Rastreabilidade:** `reuniaoService.create`;

# UC30 - Editar reunião

- **Objetivo:** alterar título, pauta, descrição, local, data e horários de uma reunião que ainda não terminou.
- **Atores:** Dono da reunião e Administrador. O Administrador da comissão também, na API.
- **RF relacionado:** RF30. RNF15.
- **Gatilho:** na aba **Dados**, toque em **Editar** e, no formulário, em **Atualizar reunião**.
- **Entradas:** os mesmos campos da criação, sem trocar a comissão e sem novos convidados neste formulário.
- **Pré-condições (deste caso):** a pessoa pode gerir a reunião. O botão só aparece se o status é `AGENDADA` e o horário final ainda não passou no aparelho.
- **Fluxo principal:**
  1. **Editar** volta para a aba Reuniões com o id.
  2. Se a pessoa é o dono ou o administrador da plataforma, abre o formulário **Editar reunião**.
  3. `update` envia `PATCH /api/reunioes/:id`.
  4. O banner mostra "Reunião atualizada com sucesso."
- **Fluxos alternativos e erros:** reunião já encerrada na API: 409 "Esta reunião já terminou e não pode mais ser alterada." Sem permissão: 403 "Você não pode editar esta reunião." O administrador da comissão vê **Editar**, mas a lista só abre o formulário para o dono ou para o administrador da plataforma. A comissão enviada é descartada: `edicaoReuniaoSchema` não a grava.
- **Pós-condições (deste caso):** a reunião atualizada. Se horário, local ou texto mudou, quem não recusou o convite recebe aviso. Mudança de horário apaga os lembretes já enviados.
- **Relações UML:** associação com Dono e Administrador.
- **Rastreabilidade:** `reuniaoService.update`;

# UC31 - Excluir reunião

- **Objetivo:** apagar a reunião e avisar quem ainda participa.
- **Atores:** Dono da reunião, Administrador e Administrador da comissão.
- **RF relacionado:** RF31.
- **Gatilho:** toque em **Excluir reunião** e confirmação em **Remover**.
- **Entradas:** id; sessão.
- **Pré-condições (deste caso):** a pessoa pode gerir. O botão só aparece se o status é `AGENDADA` e o horário final ainda não passou no aparelho.
- **Fluxo principal:**
  1. O diálogo pergunta "Remover reunião?" e avisa que a exclusão é permanente e que os participantes serão avisados.
  2. `delete` envia `DELETE /api/reunioes/:id`.
  3. A API apaga a reunião, grava o aviso e a tela volta.
- **Fluxos alternativos e erros:** sem permissão: 403 "Você não pode remover esta reunião." Inexistente: 404 "Reunião não encontrada." Cancelar o diálogo não chama a API. A API não exige que a reunião ainda esteja agendada.
- **Pós-condições (deste caso):** a linha some. Quem não recusou o convite recebe o aviso "Reunião excluída".
- **Relações UML:** associação com Dono, Administrador e Administrador da comissão.
- **Rastreabilidade:** `reuniaoService.delete`;

# UC32 - Convidar participantes

- **Objetivo:** enviar convite a membros da comissão que ainda não foram convidados.
- **Atores:** Dono da reunião, Administrador e Administrador da comissão.
- **RF relacionado:** RF32. RNF16.
- **Gatilho:** na aba **Participantes**, toque em **Convidar participantes** e envio no painel.
- **Entradas:** ids dos membros.
- **Pré-condições (deste caso):** a pessoa pode gerir. O botão só aparece se o status é `AGENDADA` e o horário final ainda não passou no aparelho.
- **Fluxo principal:**
  1. O painel **Convidar participantes** lista membros da comissão que ainda não têm convite.
  2. `inviteMembers` envia `POST /api/reunioes/:id/convites`.
  3. O banner mostra "Convites enviados com sucesso."
- **Fluxos alternativos e erros:** lista vazia no painel: "Todos os membros da comissão já foram convidados." Sem seleção, o envio fica desligado. Criador ou pessoa de fora: 400 "Convide apenas membros da comissão, sem incluir o criador." Sem permissão: 403 "Você não pode convidar membros para esta reunião." Quem já tinha convite não recebe outro.
- **Pós-condições (deste caso):** um `ConviteReuniao` `PENDENTE` para cada pessoa nova, e o e-mail do convite.
- **Relações UML:** associação com Dono, Administrador e Administrador da comissão.
- **Rastreabilidade:** `reuniaoService.inviteMembers`;

# UC33 - Responder convite

- **Objetivo:** aceitar ou recusar o convite pendente da própria pessoa.
- **Atores:** Membro da comissão.
- **RF relacionado:** RF33.
- **Gatilho:** no sino, toque em **Aceitar** ou **Recusar**.
- **Entradas:** id do convite e status `ACEITO` ou `RECUSADO`.
- **Pré-condições (deste caso):** o convite é da pessoa, está `PENDENTE` e a reunião ainda não terminou nem foi cancelada.
- **Fluxo principal:**
  1. A aba carrega `GET /api/reunioes/convites`.
  2. **Aceitar** ou **Recusar** envia `PATCH /api/reunioes/convites/:inviteId/responder`.
  3. O convite sai da lista de pendentes. Se foi aceito, a reunião entra na lista.
- **Fluxos alternativos e erros:** já respondido: 409 "Este convite já foi respondido." Reunião cancelada: 409 "Não é possível responder a um convite cancelado." Reunião já terminada: 410 "Esta reunião já terminou; o convite não pode mais ser respondido." Convite de outra pessoa: 403 "Você não pode responder a este convite." Inexistente: 404 "Convite não encontrado." Falha na tela: "Não foi possível responder ao convite."
- **Pós-condições (deste caso):** o convite fica `ACEITO` ou `RECUSADO`, com `respondidoAt`.
- **Relações UML:** associação com Membro da comissão.
- **Rastreabilidade:** `reuniaoService.respondInvite`;
