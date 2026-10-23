# Reinicialização de subsistemas

## Descrição

Este caso de uso ocorre quando o administrador deseja iniciar, parar ou reiniciar um subsistema pelo painel de gestão ou pelo app mobile, sem acessar diretamente o servidor. O sistema deve executar a ação no PM2 ou no Docker e refletir o novo status no painel.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF11) relacionado à reinicialização de subsistemas.

## Autores

Administrador (Painel de Gestão ou App Mobile)

## Pré-condição

O administrador deve possuir papel `ADMIN` e estar autenticado no painel de gestão ou no app.

## Pós-condição

O subsistema fica no estado solicitado e o painel ou o app exibe o status atualizado.

## Diagrama Geral de Casos de Uso

![Diagrama de casos de uso — Reinicialização, Setup e Reset](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/images/DCU-Gestao-Setup-Reset.svg)

Notação UML (gerado com PlantUML; a fonte `.puml` está em `documentos/entrega2_Di1/Diagramas/` no repositório). Atores com nome em itálico são abstratos; seta com triângulo vazado é generalização.
