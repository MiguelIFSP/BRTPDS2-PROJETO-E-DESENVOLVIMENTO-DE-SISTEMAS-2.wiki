Os casos de uso descrevem o comportamento básico do sistema.

## 1. Diagrama de Casos de Uso

```
flowchart LR
    Admin(("Administrador da\nOrganização"))
    
    subgraph "Módulo: Cadastro de Comissão"
        UC1(["UC01 - Cadastrar nova comissão"])
        UC2(["UC02 - Gerenciar comissões"])
        UC3(["UC03 - Gerenciar equipe da comissão"])
    end
    
    Admin --> UC1
    Admin --> UC2
    Admin --> UC3

```