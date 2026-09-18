Os casos de uso descrevem o comportamento básico do sistema.

## 1. Diagrama de Casos de Uso

```mermaid
flowchart LR
    %% Ator (usando formato de círculo duplo para diferenciar)
    Admin(("Administrador da\nOrganização"))
    
    %% Pacote vira um "subgraph"
    subgraph Modulo ["Módulo: Cadastro de Comissão"]
        direction TB
        %% Casos de uso (usando formato de pílula "([ ])")
        UC1(["UC01 - Cadastrar nova comissão"])
        UC2(["UC02 - Gerenciar comissões"])
        UC3(["UC03 - Gerenciar equipe da comissão"])
    end
    
    %% Relacionamentos
    Admin --> UC1
    Admin --> UC2
    Admin --> UC3


```