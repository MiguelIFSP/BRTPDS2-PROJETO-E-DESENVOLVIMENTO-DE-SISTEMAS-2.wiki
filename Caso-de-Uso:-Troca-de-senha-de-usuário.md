# Troca de senha de usuário

## Descrição

Este caso de uso ocorre quando o usuário autenticado deseja alterar a própria senha. O usuário deverá informar a senha atual e a nova senha, e o sistema deverá validar as informações e atualizar o registro.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF03) relacionado à troca de senha de usuário.

## Autores

Usuário

## Pré-condição

O usuário deve estar autenticado no sistema.

## Pós-condição

A senha do usuário é atualizada no sistema com o novo hash armazenado.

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

