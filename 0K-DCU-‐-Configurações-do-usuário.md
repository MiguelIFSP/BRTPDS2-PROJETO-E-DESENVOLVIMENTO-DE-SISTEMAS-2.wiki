```text
Incremento: 1
Escopo: RF04 a RF07
Responsável(eis): Cauê Watanabe de Campos
Fontes: sistema/better-meet/src/app/(tabs)/mais/perfil.tsx; sistema/better-meet/src/app/(tabs)/mais/index.tsx; sistema/better-meet/src/app/recuperar-senha.tsx; sistema/better-meet/src/app/redefinir-senha.tsx; sistema/better-meet/src/services/usuarioService.ts; sistema/better-meet/src/services/authService.ts; sistema/api/src/lib/auth.ts
```

Este bloco é a conta de quem já entrou: a pessoa troca a senha, recupera a conta, altera os dados pessoais e escolhe o tema. O Administrador faz o mesmo na própria conta.

# Atores

| Ator | Tipo | Generalização | Responsabilidade | Evidência |
|---|---|---|---|---|
| Usuário | Humano | Nenhuma | Troca a senha, recupera a conta, altera nome e e-mail e escolhe o tema | `perfil.tsx`; `auth.ts` |
| Administrador | Humano | Usuário | Faz as mesmas quatro ações na própria conta | `requireSelf` |

## Diagrama

<img width="325" height="387" alt="image" src="https://github.com/user-attachments/assets/2510ebf9-1bca-4a14-b4d4-b66e06137aca" />


# UC4 - Troca de senha de usuário

- **Objetivo:** substituir a senha de quem está autenticado, conferindo a senha atual.
- **Atores:** Usuário. O Administrador também, pela generalização, na própria conta.
- **RF relacionado:** RF04. RNF04.
- **Gatilho:** toque em **Salvar senha** no perfil.
- **Entradas:** senha atual; nova senha; confirmação da nova senha.
- **Pré-condições (deste caso):** a pessoa está na própria conta. A nova senha tem de 8 a 72 caracteres, com maiúscula, minúscula e número, e é diferente da atual.
- **Fluxo principal:**
  1. `PerfilScreen.handlePasswordChange` valida a senha forte e a confirmação.
  2. `usuarioService.updatePassword` envia `PATCH /api/usuarios/:id/senha`.
  3. `changePassword` com `revokeOtherSessions: true` grava o scrypt.
  4. A tela mostra "Senha alterada com sucesso."
- **Fluxos alternativos e erros:** senha fraca ou confirmação diferente não chama a API. Senha nova igual à atual responde 400 "A nova senha deve ser diferente da atual." Senha atual errada responde 401 "Senha atual incorreta."
- **Pós-condições (deste caso):** `Account.password` fica em scrypt. As outras sessões dessa conta são revogadas.
- **Relações UML:** associação com Usuário. Administrador alcança o caso pela generalização, só para a própria conta.
- **Rastreabilidade:** `usuarioService.updatePassword`;

# UC5 - Recuperação de conta

- **Objetivo:** enviar o link de nova senha e, com o código, gravar a senha nova. O pedido não revela se o e-mail existe.
- **Atores:** Usuário. O Administrador também, pela generalização, na própria conta.
- **RF relacionado:** RF05. RNF04 e RNF05.
- **Gatilho:** envio do e-mail em **Recuperar conta**, e depois o envio do código com a senha nova.
- **Entradas:** e-mail, no pedido. Código, nova senha e confirmação, na gravação.
- **Pré-condições (deste caso):** não há sessão. A senha nova segue a regra forte.
- **Fluxo principal:**
  1. `RecuperarSenhaScreen.handleSubmit` envia o e-mail.
  2. `authService.requestPasswordReset` envia `POST /api/auth/request-password-reset`.
  3. A tela mostra "Se este e-mail estiver cadastrado, enviamos um link para redefinir a senha. Ele vale por 30 minutos."
  4. `RedefinirSenhaScreen.handleSubmit` valida a senha e a confirmação.
  5. `authService.resetPassword` envia `POST /api/auth/reset-password`.
  6. A tela mostra "Senha redefinida. Entre com a nova senha."
- **Fluxos alternativos e erros:** e-mail cadastrado ou não recebe a mesma resposta 200. Erro que não seja rede nem limite é engolido no pedido. Mais tentativas do que o teto responde 429 "Muitas tentativas. Aguarde alguns minutos e tente de novo." Senha fraca ou confirmação diferente não chama a API. Código inválido ou expirado abre "Este link venceu ou já foi usado. Peça um novo."
- **Pós-condições (deste caso):** quando a conta existe, o token vale 30 minutos. A senha gravada fica em scrypt e as sessões anteriores são revogadas.
- **Relações UML:** associação com Usuário. Administrador alcança o caso pela generalização, só para a própria conta.
- **Rastreabilidade:** `authService.requestPasswordReset` e `authService.resetPassword`;

# UC6 - Alteração de dados pessoais

- **Objetivo:** gravar o nome na hora e pedir confirmação quando o e-mail muda.
- **Atores:** Usuário. O Administrador também, pela generalização, na própria conta.
- **RF relacionado:** RF06.
- **Gatilho:** toque em **Salvar alterações** no perfil.
- **Entradas:** nome; e-mail.
- **Pré-condições (deste caso):** a pessoa está na própria conta. O nome tem de 2 a 80 caracteres. O e-mail tem até 160.
- **Fluxo principal:**
  1. `PerfilScreen.handleProfileUpdate` envia nome e e-mail.
  2. `usuarioService.updateProfile` envia `PATCH /api/usuarios/:id`.
  3. O nome é gravado na hora.
  4. Se o e-mail mudou, `changeEmail` envia o link. O e-mail antigo continua sendo o login até a confirmação.
- **Fluxos alternativos e erros:** e-mail de outra conta responde 409 "Este e-mail já está cadastrado." E-mail novo e livre mostra "Enviamos um link de confirmação para `<e-mail>`. O e-mail atual continua valendo até você confirmar."
- **Pós-condições (deste caso):** `User.name` muda na hora. `User.email` só muda depois da confirmação.
- **Relações UML:** associação com Usuário. Administrador alcança o caso pela generalização, só para a própria conta.
- **Rastreabilidade:** `usuarioService.updateProfile`;

# UC7 - Tema preferido do aplicativo

- **Objetivo:** gravar claro, escuro ou o tema do aparelho.
- **Atores:** Usuário. O Administrador também, pela generalização, na própria conta.
- **RF relacionado:** RF07.
- **Gatilho:** toque em **Claro**, **Escuro** ou **Sistema** na aba Mais.
- **Entradas:** `light`, `dark` ou `system`.
- **Pré-condições (deste caso):** a pessoa está na própria conta.
- **Fluxo principal:**
  1. `useThemePreference.changeTheme` envia o valor escolhido.
  2. `PATCH /api/usuarios/:id/tema` grava `User.themePreference`.
  3. A interface muda sem sair da aba.
- **Fluxos alternativos e erros:** outro valor responde 400 "Tema inválido. Use: light, dark ou system."
- **Pós-condições (deste caso):** o próximo `GET /usuarios/me` devolve o mesmo tema.
- **Relações UML:** associação com Usuário. Administrador alcança o caso pela generalização, só para a própria conta.
- **Rastreabilidade:** `useThemePreference.changeTheme`;
