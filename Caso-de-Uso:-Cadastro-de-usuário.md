```text
Incremento: 1
Escopo: UC01 a UC03; RF01 a RF03
Data de revisão: 2026-11-27
Responsável(eis): Breno Nobre de Souza
Estado: Finalizado
Fontes: sistema/better-meet/src/app/usuario.tsx; sistema/better-meet/src/services/authService.ts; sistema/api/src/lib/auth.ts; sistema/api/src/services/organizacaoService.ts; sistema/better-meet/src/app/(tabs)/organizacao/index.tsx; sistema/better-meet/src/app/(tabs)/organizacao/[id].tsx
```

Os identificadores UC01 a UC16 também aparecem na documentação do Di1, em monitoramento e relatórios. Nesta entrega a numeração segue a ordem do curso: cadastro de usuário, configurações de usuário e, em seguida, organização. [A CONFIRMAR]

Este bloco tem três casos: a pessoa se cadastra, solicita acesso a uma organização e o administrador gerencia as pessoas dentro dela.

A troca de senha, a recuperação, os dados pessoais e o tema estão em [configuracoes_usuario_casos_de_uso.md](configuracoes_usuario_casos_de_uso.md). A organização em si começa no UC09, em [organizacao_casos_de_uso.md](organizacao_casos_de_uso.md).

Há uma generalização: Administrador é um Usuário, então também cadastra e solicita acesso. Não há `include` nem `extend`.

# Atores

| Ator | Tipo | Generalização | Responsabilidade | Evidência |
|---|---|---|---|---|
| Usuário | Humano | Nenhuma | Cadastra a conta e solicita acesso. A conta nova nasce `Role.USER` | `auth.ts`; `Role` default `USER` |
| Administrador | Humano | Usuário | Gerencia as pessoas da organização: inclui, muda o papel e remove. Também aceita ou recusa o pedido de acesso | `PapelOrganizacao.CRIADOR`; `assertCanManage`; `assertPodeAnalisarPedido` |

No código, quem gerencia não é um único papel. Incluir pode o criador, o gerente, o moderador ou o `Role.ADMIN` da plataforma. Promover e remover ficam com o criador (e o administrador da plataforma, via `assertCanManage`); o gerente também remove. Aceitar ou recusar o pedido fica só com o criador ou o gerente da organização: `Role.ADMIN` não analisa pedido só por ser administrador da plataforma.

### UC01 — Cadastrar no sistema

- **Objetivo:** criar a conta na plataforma, ainda sem confirmar o e-mail.
- **Atores:** Usuário. O Administrador também, pela generalização.
- **RF relacionado:** RF01.
- **Gatilho:** toque em **Criar conta** na tela de cadastro.
- **Entradas:** nome; e-mail; senha; confirmação da senha.
- **Pré-condições (deste UC):** a pessoa ainda não precisa de sessão. A senha tem de 8 a 72 caracteres, com maiúscula, minúscula e número.
- **Fluxo principal:**
  1. `UsuarioScreen.handleCreateUser` valida o formulário.
  2. `authService.signUp` envia `POST /api/auth/sign-up/email`.
  3. A conta nova fica com `role` `USER` e `emailVerified` falso.
  4. A tela passa para **Confirme seu e-mail**.
- **Fluxos alternativos e erros:** campo inválido não chama a API. E-mail já cadastrado recebe a mesma resposta 200: o app não diz que a conta existe. **Reenviar** chama `resendVerification`.
- **Pós-condições (deste UC):** existe `User` e uma `Account` de credencial. A pessoa ainda não entra enquanto o e-mail não for confirmado.
- **Relações UML:** associação com Usuário. Administrador alcança o caso pela generalização.
- **Rastreabilidade:** `authService.signUp`; [DS-Cadastrar-Usuario.svg](Diagramas/DS-Cadastrar-Usuario.svg).

### UC02 — Solicitar acesso

- **Objetivo:** pedir entrada numa organização já aceita. Quem administra a organização aceita ou recusa.
- **Atores:** Usuário, na solicitação. Administrador, na resposta do pedido.
- **RF relacionado:** RF02. RNF01 e RNF02.
- **Gatilho:** toque em **Solicitar acesso** na seção **Pedir acesso**. A resposta é o toque em **Aceitar** ou **Recusar**.
- **Entradas:** `id` da organização; `Authorization`. Na resposta, `status` (`ACEITO` ou `RECUSADO`) e `userId` de quem pediu.
- **Pré-condições (deste UC):** conta autenticada. A organização está `ACEITA` e a pessoa ainda não é membro. Quem responde é `CRIADOR` ou `GERENTE` dessa organização.
- **Fluxo principal:**
  1. `loadOrganizacoes` chama `listDisponiveis` e a seção **Pedir acesso** mostra as organizações aceitas sem a pessoa, com o pedido dela se já existir. A busca por nome fica no aparelho.
  2. `handleSolicitar` envia `POST /api/organizacoes/:id/pedidos`. Sem pedido anterior, a API cria a linha `PENDENTE`. Com pedido `RECUSADO` ou `ACEITO`, reabre a mesma linha.
  3. A API responde 201 e o banner mostra "Pedido de acesso enviado."
  4. `carregarPedidos` lista os pedidos `PENDENTE` para o criador ou o gerente.
  5. **Aceitar** cria `OrganizacaoMembro` com papel `MEMBRO` e marca o pedido `ACEITO`. **Recusar** marca o pedido `RECUSADO`. O banner mostra "Pedido aceito." ou "Pedido recusado."
- **Fluxos alternativos e erros:** 404 "Organização aprovada não encontrada." 409 "Você já é membro desta organização." 409 "Você já solicitou acesso a esta organização." se o pedido já está `PENDENTE`. 403 "Somente o criador ou o gerente pode analisar pedidos de acesso." 404 "Pedido de acesso não encontrado." se o pedido não está pendente.
- **Pós-condições (deste UC):** uma única linha de pedido por pessoa e organização. No aceite, existe o vínculo de membro. Na recusa, a pessoa continua de fora.
- **Relações UML:** associação com Usuário. A resposta do pedido é deste mesmo caso, feita pelo Administrador.
- **Rastreabilidade:** `organizacaoService.solicitarAcesso` e `responderPedido`; [DS-Solicitar-Acesso-Organizacao.svg](Diagramas/DS-Solicitar-Acesso-Organizacao.svg); [DS-Responder-Pedido-Acesso.svg](Diagramas/DS-Responder-Pedido-Acesso.svg).

### UC03 — Gerenciar usuários

- **Objetivo:** incluir, promover, rebaixar ou remover uma pessoa dentro da organização.
- **Atores:** Administrador.
- **RF relacionado:** RF03. RNF02 e RNF03.
- **Gatilho:** toque em **Adicionar à organização**, **Promover**, **Rebaixar** ou **Remover**.
- **Entradas:** no convite, `email`. Na troca de papel, `papel`. Na remoção, o `userId`. Mais o `id` da organização e `Authorization`.
- **Pré-condições (deste UC):** organização `ACEITA` na tela. O alvo da troca ou da remoção não é o criador. A tela anda um papel por vez e não oferece `CRIADOR`. Isto não muda o `Role` da plataforma.
- **Fluxo principal:**
  1. **Adicionar** envia `POST /api/organizacoes/:id/membros`. A conta já existe e entra como `MEMBRO`. Pedido `PENDENTE` dessa pessoa passa a `ACEITO`.
  2. **Promover** ou **Rebaixar** abre o diálogo sem chamar a API. A confirmação envia `PATCH /api/organizacoes/:id/membros/:userId`. A transação confere o teto e grava o papel. O banner mostra "`<nome>` agora é `<papel>`."
  3. **Remover** abre o diálogo sem chamar a API. A confirmação envia `DELETE /api/organizacoes/:id/membros/:userId` sem corpo. A API responde 200 "Membro removido com sucesso."
- **Fluxos alternativos e erros:** 404 "Usuário não encontrado. A pessoa precisa criar uma conta primeiro." 409 "Este usuário já é membro da organização." 403 "Somente criador, gerente ou moderador pode adicionar membros." 403 "Somente o criador pode promover ou rebaixar membros." 409 "Esta organização já possui o máximo de 1 gerente(es)." ou "Esta organização já possui o máximo de 2 moderador(es)." 400 "O criador não pode ser removido da organização." 409 "Escolha quem vai assumir cada comissão listada antes de continuar." A tela não escolhe o sucessor.
- **Pós-condições (deste UC):** a pessoa incluída tem uma linha `MEMBRO`. O papel alterado respeita um criador, no máximo um gerente e no máximo dois moderadores. A pessoa removida sai da organização; a conta na plataforma continua.
- **Relações UML:** associação com Administrador.
- **Rastreabilidade:** `addMember`, `updateMemberRole` e `removeMember`; [DS-Adicionar-Membro-Organizacao.svg](Diagramas/DS-Adicionar-Membro-Organizacao.svg); [DS-Alterar-Papel-Membro.svg](Diagramas/DS-Alterar-Papel-Membro.svg); [DS-Remover-Membro-Organizacao.svg](Diagramas/DS-Remover-Membro-Organizacao.svg).

# Auditoria

| Elipse | Ficha | Pré-condições | Pós-condições | Fluxos e erros | Verificado no código |
|---|---|---|---|---|---|
| UC01 — Cadastrar no sistema | Ficha acima | Sim | Sim | Sim | Sim |
| UC02 — Solicitar acesso | Ficha acima | Sim | Sim | Sim | Sim |
| UC03 — Gerenciar usuários | Ficha acima | Sim | Sim | Sim | Sim |

# Diagrama
<img width="446" height="216" alt="image" src="https://github.com/user-attachments/assets/fd49a021-209d-44cc-9b81-e9a057d9f9f3" />
