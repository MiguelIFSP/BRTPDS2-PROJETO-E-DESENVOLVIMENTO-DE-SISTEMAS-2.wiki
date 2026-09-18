Os casos de uso descrevem o comportamento básico do sistema.

```
classDiagram
    class Organization {
        +UUID id
        +String name
    }
    class Committee {
        +UUID id
        +String name
        +String description
        +UUID organizationId
        +DateTime createdAt
        +create()
        +update()
        +delete()
    }
    class User {
        +UUID id
        +String name
    }
    class CommitteeTeam {
        +UUID committeeId
        +UUID userId
        +String role
        +DateTime joinedAt
        +addMember()
        +removeMember()
    }

    Organization "1" -- "*" Committee : possui
    Committee "1" -- "*" CommitteeTeam : contem
    User "1" -- "*" CommitteeTeam : atua em


```