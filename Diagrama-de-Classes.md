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

- A modelagem relacional já representa as associações por meio de chaves estrangeiras e tabelas de junção.
- `OrganizacaoMembro` atua como entidade associativa entre `User` e `Organizacao`.
- `ComissaoEquipe` atua como entidade associativa entre `User` e `Comissao`.
- `PasswordResetToken` guarda tokens temporários para recuperação de senha.
- O diagrama mostra os conceitos principais do domínio, sem redundância com as relações já existentes no banco.
