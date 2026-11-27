```text
Incremento: 1
Escopo: RF08 a RF14
Responsável(eis): Cauê Watanabe de Campos
Fontes: sistema/api/src/routes/organizacaoRoutes.ts; sistema/api/src/services/organizacaoService.ts; sistema/better-meet/src/app/(tabs)/organizacao/index.tsx; sistema/better-meet/src/app/(tabs)/organizacao/[id].tsx
```

Este bloco é a organização em si: a pessoa solicita a criação, consulta e, quando pode, renomeia. O administrador aceita ou recusa. O criador exclui.

# Atores

| Ator | Tipo | Generalização | Responsabilidade | Evidência |
|---|---|---|---|---|
| Usuário | Humano | Nenhuma | Solicita a criação e vê as organizações das quais participa | `Role.USER`; `getMine` |
| Administrador | Humano | Nenhuma | Vê todas, aceita ou recusa, renomeia e exclui. `assertCanManage` libera `Role.ADMIN` | `requireAdmin`; `assertCanManage` |
| Criador da organização | Humano | Nenhuma | Papel `CRIADOR`. Renomeia e exclui | `PapelOrganizacao.CRIADOR` |
| Gerente da organização | Humano | Nenhuma | Papel `GERENTE`. Renomeia. Não exclui | `assertCanManage` |
| Moderador da organização | Humano | Nenhuma | Papel `MODERADOR`. Abre a organização da qual participa | `getById` |
| Membro da organização | Humano | Nenhuma | Papel `MEMBRO`. Abre a organização da qual participa | `getById` |

## Diagrama

![Casos de uso da organização](Diagramas/DCU-Organizacao.svg)

# UC8 - Solicitar criação de organização

- **Objetivo:** gravar uma organização pendente, com o solicitante como criador.
- **Atores:** Usuário e Administrador.
- **RF relacionado:** RF08.
- **Gatilho:** toque em **Criar organização** e, no painel **Nova organização**, toque de novo em **Criar organização**.
- **Entradas:** nome; sessão.
- **Pré-condições (deste caso):** conta autenticada. O painel mostra "Aguardando aprovação" e não deixa escolher o status.
- **Fluxo principal:**
  1. `handleCreate` valida o nome.
  2. O app envia `POST /api/organizacoes`.
  3. `organizacaoService.create` grava `status` `PENDENTE` e o membro `CRIADOR`.
  4. O banner mostra "`<nome>` foi criada e está aguardando aprovação do administrador."
- **Fluxos alternativos e erros:** nome vazio ou com mais de 80 caracteres fica no campo e não chama a API. Nome vazio na API: "O nome da organização é obrigatório." Nome acima de 80: "O nome da organização deve ter no máximo 80 caracteres."
- **Pós-condições (deste caso):** uma `Organizacao` pendente e uma linha em `OrganizacaoMembro` do solicitante.
- **Relações UML:** associação com Usuário e com Administrador.
- **Rastreabilidade:** `organizacaoService.create`;

# UC9 - Consultar as próprias organizações

- **Objetivo:** ver as organizações das quais a pessoa é membro.
- **Atores:** Usuário e Administrador.
- **RF relacionado:** RF09.
- **Gatilho:** a aba Organização ganha foco, para quem não é administrador.
- **Entradas:** sessão. O id sai da sessão.
- **Pré-condições (deste caso):** conta autenticada. Na tela do administrador esta rota não é chamada: o chip **Minhas** filtra a lista de todas.
- **Fluxo principal:**
  1. `loadOrganizacoes` chama `organizacaoService.listMine`.
  2. A API responde 200 com as organizações em que `membros` contém o usuário.
  3. A seção **Minhas organizações** desenha os cards.
- **Fluxos alternativos e erros:** lista vazia mostra "Você ainda não participa de nenhuma organização."
- **Pós-condições (deste caso):** nenhuma gravação.
- **Relações UML:** associação com Usuário e com Administrador.
- **Rastreabilidade:** `organizacaoService.getMine`;

# UC10 - Consultar todas as organizações

- **Objetivo:** ver todas as organizações da plataforma.
- **Atores:** Administrador.
- **RF relacionado:** RF10. RNF06.
- **Gatilho:** a aba Organização ganha foco, com `role` `ADMIN`.
- **Entradas:** sessão.
- **Pré-condições (deste caso):** a conta lida no banco tem `Role.ADMIN`.
- **Fluxo principal:**
  1. `loadOrganizacoes` chama `organizacaoService.listAll`.
  2. `requireAdmin` deixa a rota seguir.
  3. A API responde 200 com todas as organizações.
  4. Os chips **Minhas**, **Pendentes** e **Todas** filtram essa lista no aparelho.
- **Fluxos alternativos e erros:** outro papel recebe 403 "Acesso restrito ao administrador." Lista vazia mostra "Nenhuma organização cadastrada."
- **Pós-condições (deste caso):** nenhuma gravação. Card `PENDENTE` mostra **Aceitar** e **Recusar**.
- **Relações UML:** associação com Administrador.
- **Rastreabilidade:** `organizacaoService.getAll`;

# UC11 - Consultar uma organização

- **Objetivo:** abrir nome, status, criador, data, equipe e comissões de uma organização.
- **Atores:** Administrador, Criador, Gerente, Moderador e Membro.
- **RF relacionado:** RF11.
- **Gatilho:** toque no card da organização.
- **Entradas:** sessão; id da organização.
- **Pré-condições (deste caso):** conta autenticada. A pessoa é administradora da plataforma ou tem linha em `OrganizacaoMembro`.
- **Fluxo principal:**
  1. `openOrganizacao` navega para `/organizacao/[id]`.
  2. A tela chama `organizacaoService.getById`.
  3. A API responde 200, com os membros ordenados por papel.
- **Fluxos alternativos e erros:** 400 "Identificador da organização inválido." 404 "Organização não encontrada." 403 "Você não é membro desta organização."
- **Pós-condições (deste caso):** nenhuma gravação.
- **Relações UML:** associação com os cinco atores.
- **Rastreabilidade:** `organizacaoService.getById`;

# UC12 - Renomear organização

- **Objetivo:** trocar o nome, sem mudar o status nem a equipe.
- **Atores:** Administrador, Criador e Gerente.
- **RF relacionado:** RF12. RNF06.
- **Gatilho:** toque em **Editar** e depois em **Salvar alterações**.
- **Entradas:** nome; id da organização; sessão.
- **Pré-condições (deste caso):** na API, `Role.ADMIN` ou papel `CRIADOR` ou `GERENTE`. Na tela, o botão **Editar** só aparece nesses casos.
- **Fluxo principal:**
  1. O painel **Editar organização** valida o nome.
  2. O app envia `PATCH /api/organizacoes/:id`.
  3. `organizacaoService.update` grava só o `nome`.
  4. A API responde 200 e a tela mostra o nome novo.
- **Fluxos alternativos e erros:** nome inválido fica no campo e não chama a API. 403 "Somente o criador ou o gerente pode editar a organização." 404 "Organização não encontrada."
- **Pós-condições (deste caso):** `Organizacao.nome` é o texto enviado, já com `trim`.
- **Relações UML:** associação com os três atores.
- **Rastreabilidade:** `organizacaoService.update`;

# UC13 - Analisar solicitação de organização

- **Objetivo:** aceitar ou recusar a organização solicitada.
- **Atores:** Administrador.
- **RF relacionado:** RF13. RNF06.
- **Gatilho:** toque em **Aceitar** ou **Recusar** no card pendente, ou na tela da organização pendente.
- **Entradas:** `ACEITA` ou `RECUSADA`; id da organização; sessão.
- **Pré-condições (deste caso):** `Role.ADMIN`. Na tela, os botões só aparecem com status `PENDENTE`.
- **Fluxo principal:**
  1. `updateStatus` envia `PATCH /api/organizacoes/:id/status`.
  2. `requireAdmin` confere o papel lido no banco.
  3. `organizacaoService.updateStatus` grava o status. O criador já existe desde a solicitação de criação.
  4. O banner mostra "Solicitação aceita." ou "Solicitação recusada."
- **Fluxos alternativos e erros:** 403 "Acesso restrito ao administrador." 400 "Status inválido." 404 "Organização não encontrada." A API não confere o status anterior.
- **Pós-condições (deste caso):** `Organizacao.status` é o valor enviado.
- **Relações UML:** associação com Administrador.
- **Rastreabilidade:** `organizacaoService.updateStatus`;

# UC14 - Excluir organização

- **Objetivo:** apagar a organização e o que depende dela.
- **Atores:** Administrador e Criador.
- **RF relacionado:** RF14. RNF06.
- **Gatilho:** toque em **Excluir organização** e confirmação **Excluir**.
- **Entradas:** id da organização; sessão. Sem corpo.
- **Pré-condições (deste caso):** na API, `Role.ADMIN` ou papel `CRIADOR`. O botão aparece quando `isCreator` é verdadeiro, e esse flag inclui o administrador.
- **Fluxo principal:**
  1. O diálogo **Excluir organização?** abre sem chamar a API.
  2. A confirmação chama `organizacaoService.delete`.
  3. A API apaga a `Organizacao`. Membros, pedidos e comissões saem por `ON DELETE CASCADE`.
  4. A API responde 200 "Organização excluída com sucesso." e a tela sai do detalhe.
- **Fluxos alternativos e erros:** cancelar o diálogo não chama a API. 403 "Somente o criador pode excluir a organização." 404 "Organização não encontrada."
- **Pós-condições (deste caso):** não restam a organização nem os membros dela.
- **Relações UML:** associação com Administrador e com Criador.
- **Rastreabilidade:** `organizacaoService.delete`;
