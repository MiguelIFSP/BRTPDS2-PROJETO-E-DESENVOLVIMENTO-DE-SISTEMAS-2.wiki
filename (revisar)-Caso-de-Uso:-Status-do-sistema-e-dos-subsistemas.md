> **Consolidação concluída em 27/11/2026. Documento histórico.**
> Referência vigente: [DCU - Status do sistema](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/DCU-%E2%80%90-Status-do-sistema). Este endereço foi mantido para preservar links. O rótulo no nome não é mais pendência.
> O texto abaixo é uma versão anterior e não é a especificação atual.

<details>
<summary>Consultar texto histórico - não vigente</summary>

# Status do sistema e dos subsistemas

## Descrição

Este caso de uso ocorre quando o usuário autenticado deseja consultar o status atual e o histórico dos subsistemas do Better Meet, e também de forma automática, quando o sistema verifica periodicamente a saúde de cada subsistema ou quando um sistema externo reporta o próprio status.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF09) relacionado ao status do sistema e dos subsistemas.

## Autores

Usuário do App Mobile, Administrador (Painel de Gestão ou App Mobile), Cron de Monitoramento, App Mobile, Painel de Gestão (web), API de Gestão e Script de setup (start-all.ps1)

## Pré-condição

Para consultar, o usuário deve estar autenticado no sistema. Para reportar status ou disparar uma checagem imediata, o sistema externo deve possuir a chave de API interna.

## Pós-condição

O histórico de status dos subsistemas é atualizado e o usuário visualiza o status atual e o histórico dos últimos 30 dias.

## Diagrama Geral de Casos de Uso

![Diagrama de casos de uso — Status do Sistema](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/images/DCU-Status-do-Sistema.svg)

Notação UML (gerado com PlantUML; a fonte `.puml` está em `documentos/entrega2_Di1/Diagramas/` no repositório). Atores com nome em itálico são abstratos; seta com triângulo vazado é generalização.


</details>
