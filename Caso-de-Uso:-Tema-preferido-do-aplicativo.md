# Tema preferido do aplicativo

## Descrição

Este caso de uso ocorre quando o usuário autenticado deseja alterar o tema visual do aplicativo. O usuário deverá selecionar uma das opções disponíveis (claro, escuro ou seguir o sistema), e o sistema deverá aplicar o tema imediatamente e armazenar a preferência.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF06) relacionado ao tema preferido do aplicativo.

## Autores

Usuário

## Pré-condição

O usuário deve estar autenticado no sistema e só pode alterar o tema da própria conta.

## Pós-condição

A preferência de tema é armazenada no sistema e aplicada no aplicativo.

## Diagrama Geral de Casos de Uso

```mermaid
graph LR
    U[Usuário autenticado]
    V[Visitante]

    U --> UC01(Trocar senha)
    U --> UC03(Alterar dados pessoais)
    U --> UC04(Alterar tema preferido)
    V --> UC02(Recuperar conta)
```
