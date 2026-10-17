# Descrição
Este caso de uso ocorre quando o usuário deseja solicitar a criação de uma nova organização ou quando o administrador deseja gerenciar as organizações existentes no sistema.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF02) relacionado à gestão de organizações.

# Autores
Usuário / Administrador

# Pré-condição
O usuário deve estar autenticado no sistema. Para as operações administrativas, o usuário deve possuir perfil de administrador.

# Pós-condição
A solicitação de criação de organização é registrada ou a organização é gerenciada de acordo com a ação realizada pelo usuário ou administrador.

```mermaid
flowchart LR
    %% Atores
    Usuario([Usuário])
    Admin([Administrador])

    %% Herança (Administrador herda Usuário)
    Admin -->|Herda| Usuario

    %% Casos de Uso
    UC1([Solicita criação de nova organização])
    UC2([Autorizar / Revogar organização])
    UC3([Gerenciar organizações])

    %% Associações
    Usuario --- UC1
    Admin --- UC2
    Admin --- UC3
```
