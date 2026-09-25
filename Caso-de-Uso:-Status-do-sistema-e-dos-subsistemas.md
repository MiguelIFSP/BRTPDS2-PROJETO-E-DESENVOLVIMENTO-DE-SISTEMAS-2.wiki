# Status do sistema e dos subsistemas

## Descrição

Este caso de uso ocorre quando o usuário autenticado deseja consultar o status atual e o histórico dos subsistemas do Better Meet, e também de forma automática, quando o sistema verifica periodicamente a saúde de cada subsistema ou quando um sistema externo reporta o próprio status.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF09) relacionado ao status do sistema e dos subsistemas.

## Autores

Usuário do App Mobile, Administrador (Painel de Gestão), Agendador de Monitoramento, App Mobile, Painel de Gestão (web) e API de Gestão

## Pré-condição

Para consultar, o usuário deve estar autenticado no sistema. Para reportar status ou disparar uma checagem imediata, o sistema externo deve possuir a chave de API interna.

## Pós-condição

O histórico de status dos subsistemas é atualizado e o usuário visualiza o status atual e o histórico dos últimos 30 dias.

## Diagrama Geral de Casos de Uso

```mermaid
graph LR
    U[Usuário do App Mobile]
    A[Administrador - Painel de Gestão]
    C[Agendador de Monitoramento]
    S[App Mobile / Painel web / API de Gestão]
    P[Painel de Gestão - web]

    U --> UC01(Consultar status atual)
    A --> UC01
    U --> UC02(Consultar histórico de um subsistema)
    A --> UC02
    A --> UC03(Consultar relatório diário de status)
    C --> UC04(Executar checagem periódica)
    S --> UC05(Reportar status de um subsistema)
    P --> UC06(Disparar checagem imediata)
```
