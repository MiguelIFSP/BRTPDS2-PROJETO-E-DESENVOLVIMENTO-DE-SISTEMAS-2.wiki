# Reinicialização de subsistemas

## Descrição

Este caso de uso ocorre quando o administrador deseja iniciar, parar ou reiniciar um subsistema pelo painel de gestão, sem acessar diretamente o servidor. O sistema deve executar a ação no PM2 ou no Docker e refletir o novo status no painel.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF11) relacionado à reinicialização de subsistemas.

## Autores

Administrador (Painel de Gestão)

## Pré-condição

O administrador deve possuir papel `ADMIN` e estar autenticado no painel de gestão.

## Pós-condição

O subsistema fica no estado solicitado e o painel exibe o status atualizado.

## Diagrama Geral de Casos de Uso

```mermaid
graph LR
    A[Administrador - Painel de Gestão]
    G[API de Gestão]
    PM2[PM2]
    D[Docker Engine]
    M[API de Monitoramento]

    A --> UC01(Autenticar administrador)
    A --> UC02(Iniciar, parar ou reiniciar um subsistema)
    A --> UC03(Reiniciar a própria API de Gestão)
    G --> UC04(Reportar o próprio status ao iniciar e parar)
    UC02 --> PM2
    UC02 --> D
    UC02 --> M
    UC03 --> PM2
    UC04 --> M
```
