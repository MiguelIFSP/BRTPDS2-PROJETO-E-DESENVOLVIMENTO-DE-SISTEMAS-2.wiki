```text
Incremento: 1
Escopo: RF01 a RF03
Responsável(eis): Breno Nobre de Souza
Fontes: sistema/better-meet/src/app/usuario.tsx; sistema/better-meet/src/app/login.tsx; sistema/better-meet/src/services/authService.ts; sistema/api/src/lib/auth.ts
```

Este bloco é o cadastro da pessoa: ela cria a conta e entra com e-mail e senha. O administrador gerencia as pessoas. 

# Atores

| Ator | Tipo | Generalização | Responsabilidade | Evidência |
|---|---|---|---|---|
| Usuário | Humano | Nenhuma | Cadastra a conta e entra. A conta nova nasce `Role.USER` | `auth.ts` |
| Administrador | Humano | Usuário | Gerencia as pessoas: inclui, muda o papel e remove. | `assertCanManage` |

### Diagrama

<img width="445" height="189" alt="image" src="https://github.com/user-attachments/assets/f0cfd39e-096d-4957-ad86-0c77f2ae43a7" />

## UC1 - Cadastrar no sistema

- **Objetivo:** criar a conta na plataforma, ainda sem confirmar o e-mail.
- **Atores:** Usuário. O Administrador também, pela generalização.
- **RF relacionado:** RF01.
- **Gatilho:** toque em **Criar conta** na tela de cadastro.
- **Entradas:** nome; e-mail; senha; confirmação da senha.
- **Pré-condições (deste caso):** a pessoa ainda não precisa de sessão. A senha tem de 8 a 72 caracteres, com maiúscula, minúscula e número.
- **Fluxo principal:**
  1. `UsuarioScreen.handleCreateUser` valida o formulário.
  2. `authService.signUp` envia `POST /api/auth/sign-up/email`.
  3. A conta nova fica com `role` `USER` e `emailVerified` falso.
  4. A tela passa para **Confirme seu e-mail**.
- **Fluxos alternativos e erros:** campo inválido não chama a API. E-mail já cadastrado recebe a mesma resposta 200: o app não diz que a conta existe. **Reenviar** chama `resendVerification`.
- **Pós-condições (deste caso):** existe `User` e uma `Account` de credencial. A pessoa ainda não entra enquanto o e-mail não for confirmado.
- **Relações UML:** associação com Usuário. Administrador alcança o caso pela generalização.
- **Rastreabilidade:** `authService.signUp`; [DS-Cadastrar-Usuario.svg](Diagramas/DS-Cadastrar-Usuario.svg).

## UC2 - Solicitar acesso

- **Objetivo:** entrar na conta com e-mail e senha. Este caso é o login. Ninguém aprova essa entrada.
- **Atores:** Usuário. O Administrador também, pela generalização, na própria conta.
- **RF relacionado:** RF02. RNF01.
- **Gatilho:** na tela **Entrar**, toque em **Entrar**.
- **Entradas:** e-mail; senha. Sem sessão.
- **Pré-condições (deste caso):** a conta existe e o e-mail já foi confirmado.
- **Fluxo principal:**
  1. `LoginScreen.handleLogin` valida o e-mail e exige a senha.
  2. `authService.signIn` envia `POST /api/auth/sign-in/email`.
  3. Com a senha certa, a API devolve o token. O app lê `GET /usuarios/me`.
  4. O aviso mostra "Login realizado com sucesso. Bem-vindo(a), `<nome>`!" e a pessoa segue para o início.
- **Fluxos alternativos e erros:** campo inválido não chama a API. Senha vazia mostra "A senha é obrigatória." E-mail ou senha errados mostram "E-mail ou senha incorretos." E-mail ainda não confirmado abre o aviso "Seu e-mail ainda não foi confirmado..." e oferece **Reenviar e-mail**. Mais de 5 tentativas em 60 segundos responde 429 "Muitas tentativas. Aguarde alguns minutos e tente de novo."
- **Pós-condições (deste caso):** existe sessão dessa conta, válida por 7 dias. O administrador não participa da entrada de outra pessoa.
- **Relações UML:** associação com Usuário. Administrador alcança o caso pela generalização, só para a própria conta.
- **Rastreabilidade:** `authService.signIn`; [DS-Solicitar-Acesso.svg](Diagramas/DS-Solicitar-Acesso.svg).

## UC3 - Gerenciar usuários

- **Objetivo:** o administrador inclui uma pessoa, muda o papel dela ou a remove.
- **Atores:** Administrador.
- **RF relacionado:** RF03. RNF02 e RNF03.
- **Gatilho:** toque em **Adicionar à organização**, **Promover**, **Rebaixar** ou **Remover**.
- **Entradas:** e-mail, no convite. Papel, na troca. A pessoa alvo, na troca e na remoção.
- **Pré-condições (deste caso):** a pessoa incluída já tem conta. O alvo da troca ou da remoção não é o criador. A tela muda um papel por vez.
- **Fluxo principal:**
  1. **Adicionar** inclui a conta existente como membro. Se ela tinha pedido pendente, o pedido fica aceito.
  2. **Promover** ou **Rebaixar** pede confirmação e grava o papel. O aviso mostra "`<nome>` agora é `<papel>`."
  3. **Remover** pede confirmação. A API responde "Membro removido com sucesso."
- **Fluxos alternativos e erros:** 404 "Usuário não encontrado. A pessoa precisa criar uma conta primeiro." 409 "Este usuário já é membro da organização." 403 "Somente criador, gerente ou moderador pode adicionar membros." 403 "Somente o criador pode promover ou rebaixar membros." 409 quando já existe o máximo de um gerente ou de dois moderadores. 400 "O criador não pode ser removido da organização."
- **Pós-condições (deste caso):** a pessoa incluída entra como membro. O papel alterado respeita o teto. A pessoa removida perde o acesso. A conta dela na plataforma continua.
- **Relações UML:** associação com Administrador.
- **Rastreabilidade:** `addMember`, `updateMemberRole` e `removeMember`; [DS-Adicionar-Membro-Organizacao.svg](Diagramas/DS-Adicionar-Membro-Organizacao.svg); [DS-Alterar-Papel-Membro.svg](Diagramas/DS-Alterar-Papel-Membro.svg); [DS-Remover-Membro-Organizacao.svg](Diagramas/DS-Remover-Membro-Organizacao.svg).
