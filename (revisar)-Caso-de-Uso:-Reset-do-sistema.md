> **Consolidação concluída em 27/11/2026. Documento histórico.**
> Referência vigente: [DCU - Gestão do sistema](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/DCU-%E2%80%90-Gest%C3%A3o-do-sistema). Este endereço foi mantido para preservar links. O rótulo no nome não é mais pendência.
> O texto abaixo é uma versão anterior e não é a especificação atual.

<details>
<summary>Consultar texto histórico - não vigente</summary>

# Reset do sistema

## Descrição

Este caso de uso ocorre quando o administrador do servidor deseja encerrar todos os subsistemas pelo PM2, pelo painel de gestão ou pelo app mobile e, se desejado, apagar os containers e os volumes do Docker para resetar completamente os dados do sistema, podendo antes fazer o backup dos volumes definidos no `docker-compose.yml`.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF13) relacionado ao reset do sistema.

## Autores

Administrador do Servidor e, opcionalmente, Administrador (Painel de Gestão ou App Mobile)

## Pré-condição

O administrador deve ter acesso ao terminal do servidor, com PM2 e Docker instalados.

## Pós-condição

Subsistemas encerrados e, no reset completo, bancos vazios; após a reinicialização, sistema no estado de primeira instalação.

## Diagrama Geral de Casos de Uso

![Diagrama de casos de uso — Reinicialização, Setup e Reset](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/images/DCU-Gestao-Setup-Reset.svg)

Notação UML (gerado com PlantUML; a fonte `.puml` está em `documentos/entrega2_Di1/Diagramas/` no repositório). Atores com nome em itálico são abstratos; seta com triângulo vazado é generalização.


</details>
