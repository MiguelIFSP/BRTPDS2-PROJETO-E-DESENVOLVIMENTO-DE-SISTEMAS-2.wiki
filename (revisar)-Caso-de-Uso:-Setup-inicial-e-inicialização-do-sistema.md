> **Consolidação concluída em 27/11/2026. Documento histórico.**
> Referência vigente: [DCU - Gestão do sistema](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/DCU-%E2%80%90-Gest%C3%A3o-do-sistema). Este endereço foi mantido para preservar links. O rótulo no nome não é mais pendência.
> O texto abaixo é uma versão anterior e não é a especificação atual.

<details>
<summary>Consultar texto histórico - não vigente</summary>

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

![Diagrama de casos de uso — Reinicialização, Setup e Reset](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/images/DCU-Gestao-Setup-Reset.svg)

Notação UML (gerado com PlantUML; a fonte `.puml` está em `documentos/entrega2_Di1/Diagramas/` no repositório). Atores com nome em itálico são abstratos; seta com triângulo vazado é generalização.


</details>
