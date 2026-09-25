# Relatórios do sistema

## Descrição

Este caso de uso ocorre quando o usuário autenticado deseja visualizar indicadores sobre as organizações, as comissões e os usuários do sistema. O administrador visualiza os relatórios globais e o relatório de usuários; o usuário comum visualiza apenas os relatórios das organizações e comissões das quais participa.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF10) relacionado aos relatórios de usuários, organizações e comissões.

## Autores

Usuário e Administrador

## Pré-condição

O usuário deve estar autenticado no sistema. Para o relatório de usuários e os relatórios globais, deve possuir o papel de administrador.

## Pós-condição

O usuário visualiza os indicadores calculados a partir dos dados atuais do sistema.

## Diagrama Geral de Casos de Uso

```mermaid
graph LR
    U[Usuário]
    A[Administrador]

    U --> UC01(Consultar relatório das minhas organizações)
    U --> UC02(Consultar relatório das minhas comissões)
    A --> UC03(Consultar relatório de todas as organizações)
    A --> UC04(Consultar relatório de todas as comissões)
    A --> UC05(Consultar relatório de usuários)
```
