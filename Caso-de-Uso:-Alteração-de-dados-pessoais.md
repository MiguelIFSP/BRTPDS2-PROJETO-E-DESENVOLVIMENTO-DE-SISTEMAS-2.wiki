# Alteração de dados pessoais

## Descrição

Este caso de uso ocorre quando o usuário autenticado deseja alterar seus dados pessoais, como nome e e-mail. O usuário deverá informar os novos dados, e o sistema deverá validar as informações e atualizar o registro.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF05) relacionado à alteração de dados pessoais.

## Autores

Usuário

## Pré-condição

O usuário deve estar autenticado no sistema e só pode editar os dados da própria conta.

## Pós-condição

Os dados pessoais do usuário são atualizados no sistema.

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
