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
flowchart TD
    %% Atores e Herança
    classDef actor fill:#2d3748,stroke:#cbd5e0,stroke-width:2px,color:#fff;
    classDef usecase fill:#1a202c,stroke:#cbd5e0,stroke-width:2px,color:#fff;

    Usuario([Usuário]):::actor
    Administrador([Administrador]):::actor

    %% Herança (Administrador herda Usuário)
    Administrador -->|Herda| Usuario

    %% Casos de Uso com textos completos
    UC1([Solicita criação de nova organização]):::usecase
    UC2([Autorizar / Revogar organização]):::usecase
    UC3([Gerenciar organizações]):::usecase

    %% Associações
    Usuario --> UC1
    Administrador --> UC2
    Administrador --> UC3
```
