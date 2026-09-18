Os casos de uso descrevem o comportamento básico do sistema.

## Caso de uso comissão

## 1. Diagrama de Casos de Uso

```
usecaseDiagram
    actor "Administrador da Organização" as Admin
    
    package "Módulo: Cadastro de Comissão" {
        usecase "UC01 - Cadastrar nova comissão" as UC1
        usecase "UC02 - Gerenciar comissões" as UC2
        usecase "UC03 - Gerenciar equipe da comissão" as UC3
    }
    
    Admin --> UC1
    Admin --> UC2
    Admin --> UC3


```
