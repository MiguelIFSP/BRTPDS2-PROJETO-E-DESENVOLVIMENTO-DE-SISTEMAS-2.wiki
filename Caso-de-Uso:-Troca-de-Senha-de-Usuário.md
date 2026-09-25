# Troca de senha de usuário

**Descrição**  
Este caso de uso ocorre quando o usuário autenticado deseja alterar a própria senha. O usuário deverá informar a senha atual e a nova senha, e o sistema deverá validar as informações e atualizar o registro.

Para maiores informações sobre os requisitos, consulte o RF relacionado à troca de senha de usuário.

**Autores**  
Usuário

**Pré-condição**  
O usuário deve estar autenticado no sistema.

**Pós-condição**  
A senha do usuário é atualizada no sistema com o novo hash armazenado.

---

# Caso de Uso: Recuperação de conta

**Descrição**  
Este caso de uso ocorre quando o usuário perdeu o acesso à conta e deseja redefinir a senha. O usuário deverá informar o e-mail cadastrado, e o sistema deverá gerar um token temporário que permite a definição de uma nova senha.

Para maiores informações sobre os requisitos, consulte o RF relacionado à recuperação de conta.

**Autores**  
Visitante

**Pré-condição**  
O usuário não precisa estar autenticado. É necessário ter um e-mail previamente cadastrado no sistema.

**Pós-condição**  
A senha é redefinida e o token utilizado é marcado como consumido.

---

# Caso de Uso: Alteração de dados pessoais

**Descrição**  
Este caso de uso ocorre quando o usuário autenticado deseja alterar seus dados pessoais, como nome e e-mail. O usuário deverá informar os novos dados, e o sistema deverá validar as informações e atualizar o registro.

Para maiores informações sobre os requisitos, consulte o RF relacionado à alteração de dados pessoais.

**Autores**  
Usuário

**Pré-condição**  
O usuário deve estar autenticado no sistema e só pode editar os dados da própria conta.

**Pós-condição**  
Os dados pessoais do usuário são atualizados no sistema.

---

# Caso de Uso: Tema preferido do aplicativo

**Descrição**  
Este caso de uso ocorre quando o usuário autenticado deseja alterar o tema visual do aplicativo. O usuário deverá selecionar uma das opções disponíveis (claro, escuro ou seguir o sistema), e o sistema deverá aplicar o tema imediatamente e armazenar a preferência.

Para maiores informações sobre os requisitos, consulte o RF relacionado ao tema preferido do aplicativo.

**Autores**  
Usuário

**Pré-condição**  
O usuário deve estar autenticado no sistema e só pode alterar o tema da própria conta.

**Pós-condição**  
A preferência de tema é armazenada no sistema e aplicada no aplicativo.

---

# Diagrama Geral de Casos de Uso

```mermaid
graph LR
    U[Usuário autenticado]
    V[Visitante]

    U --> UC01(Trocar senha)
    U --> UC03(Alterar dados pessoais)
    U --> UC04(Alterar tema preferido)
    V --> UC02(Recuperar conta)
```

**Atores e casos de uso:**
- **Usuário autenticado** — Trocar senha, Alterar dados pessoais, Alterar tema preferido.
- **Visitante** — Recuperar conta.