# Diagrama de classes do schema.prisma

```mermaid
classDiagram
    direction LR

    class Role {
        <<enumeration>>
        USER
        ADMIN
    }

    class PapelOrganizacao {
        <<enumeration>>
        CRIADOR
        GERENTE
        MODERADOR
        MEMBRO
    }

    class User {
        +Int id
        +String name
        +String email
        +String password
        +Role role
        +DateTime createdAt
        +String? themePreference
        +ComissaoEquipe[] comissoes
        +OrganizacaoMembro[] organizacoes
        +PasswordResetToken[] passwordResetTokens
    }

    class Organizacao {
        +Int id
        +String nome
        +String status
        +Comissao[] comissoes
        +OrganizacaoMembro[] membros
    }

    class OrganizacaoMembro {
        +Int organizacaoId
        +Int userId
        +PapelOrganizacao papel
        +Organizacao organizacao
        +User user
    }

    class Comissao {
        +Int id
        +String nome
        +String? descricao
        +DateTime createdAt
        +Int organizacaoId
        +Organizacao organizacao
        +ComissaoEquipe[] equipe
    }

    class ComissaoEquipe {
        +Int comissaoId
        +Int userId
        +String papel
        +Comissao comissao
        +User user
    }

    class PasswordResetToken {
        +Int id
        +Int userId
        +String token
        +DateTime expiresAt
        +DateTime? usedAt
        +User user
    }

    User --> Role
    OrganizacaoMembro --> PapelOrganizacao
    User "1" --> "0..*" OrganizacaoMembro
    Organizacao "1" --> "0..*" OrganizacaoMembro
    Organizacao "1" --> "0..*" Comissao
    User "1" --> "0..*" ComissaoEquipe
    Comissao "1" --> "0..*" ComissaoEquipe
    User "1" --> "0..*" PasswordResetToken
```

## Observações

- Um usuário pode pertencer a várias organizações via `OrganizacaoMembro`.
- Uma organização pode ter vários membros e várias comissões.
- Cada comissao tem uma equipe de usuários, modelada em `ComissaoEquipe`.
- `PasswordResetToken` guarda tokens temporários para recuperação de senha.
- A relação `OrganizacaoMembro` centraliza o papel do usuário dentro da organização.
