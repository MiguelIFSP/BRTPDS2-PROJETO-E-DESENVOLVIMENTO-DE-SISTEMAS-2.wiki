# Setup inicial e inicialização do sistema

## Descrição

Este caso de uso ocorre quando o administrador do servidor deseja preparar e iniciar todos os subsistemas de uma só vez, executando o script `start-all.ps1`, numa máquina nova, depois de uma parada total ou depois de um reset do sistema.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF12) relacionado ao setup inicial e inicialização do sistema.

## Autores

Administrador do Servidor

## Pré-condição

Node.js e Docker Desktop devem estar instalados e em execução, e o administrador deve ter acesso ao terminal do servidor.

## Pós-condição

Bancos de dados e APIs em execução, status inicial registrado e painel de gestão acessível em `/admin`.

## Diagrama Geral de Casos de Uso

```mermaid
graph LR
    A[Administrador do Servidor]
    PM2[PM2]
    D[Docker Engine]
    M[API de Monitoramento]

    A --> UC01(Subir o ambiente completo)
    UC01 --> D
    UC01 --> PM2
    UC01 --> M
```
