# Caso de Uso: Geração de lista de presença

## Descrição

Este caso de uso ocorre quando o usuário deseja consultar a lista de presença de uma reunião, revisar a situação dos participantes e salvar uma nova versão. Também permite consultar versões anteriores e compartilhar a lista em texto ou CSV.

A implementação atual é uma prévia com dados fictícios e versões em memória.

Para mais informações, consulte os [[Requisitos Funcionais: Lista de Presença]].

## Atores

Usuário autenticado, simulando a atuação do presidente da comissão.

## Pré-condição

O usuário deve estar autenticado no aplicativo e acessar a prévia da lista de presença.

## Pós-condição

A lista é consultada, revisada ou compartilhada. O salvamento cria uma nova versão em memória e preserva as anteriores. Ao sair e voltar à tela, os exemplos iniciais são restaurados.

## Diagrama Geral de Casos de Uso

```mermaid
flowchart LR
    U[Usuário autenticado]
    U --> UC01([UC-LP01: Consultar lista])
    U --> UC04([UC-LP04: Marcar presença])
    U --> UC02([UC-LP02: Salvar versão])
    U --> UC03([UC-LP03: Consultar histórico e compartilhar])
```
