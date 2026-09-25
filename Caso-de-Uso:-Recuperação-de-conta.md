# Recuperação de conta

## Descrição

Este caso de uso ocorre quando o usuário perdeu o acesso à conta e deseja redefinir a senha. O usuário deverá informar o e-mail cadastrado, e o sistema deverá gerar um token temporário que permite a definição de uma nova senha.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF03) relacionado à recuperação de conta.

## Autores

Visitante

## Pré-condição

O usuário não precisa estar autenticado. É necessário ter um e-mail previamente cadastrado no sistema.

## Pós-condição

A senha é redefinida e o token utilizado é marcado como consumido.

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
