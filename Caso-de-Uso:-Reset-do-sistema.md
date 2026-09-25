# Reset do sistema

## Descrição

Este caso de uso ocorre quando o administrador do servidor deseja encerrar todos os subsistemas pelo PM2 ou pelo painel de gestão e, se desejado, apagar os containers e os volumes do Docker para resetar completamente os dados do sistema, podendo antes fazer o backup dos volumes definidos no `docker-compose.yml`.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF13) relacionado ao reset do sistema.

## Autores

Administrador do Servidor e, opcionalmente, Administrador (Painel de Gestão)

## Pré-condição

O administrador deve ter acesso ao terminal do servidor, com PM2 e Docker instalados.

## Pós-condição

Subsistemas encerrados e, no reset completo, bancos vazios; após a reinicialização, sistema no estado de primeira instalação.

## Diagrama Geral de Casos de Uso

```mermaid
graph LR
    A[Administrador do Servidor]
    P[Administrador - Painel de Gestão]
    PM2[PM2]
    D[Docker Engine]

    A --> UC01(Encerrar os subsistemas)
    P --> UC01
    A --> UC02(Fazer backup dos volumes)
    A --> UC03(Apagar containers e volumes)
    A --> UC04(Reinicializar o sistema)
    UC01 --> PM2
    UC02 --> D
    UC03 --> D
```
