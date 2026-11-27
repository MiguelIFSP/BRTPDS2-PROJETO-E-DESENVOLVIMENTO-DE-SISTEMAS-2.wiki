> **Consolidação concluída em 27/11/2026. Documento histórico.**
> Referência vigente: [DCU - Relatórios](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/DCU-%E2%80%90-Relat%C3%B3rios). Este endereço foi mantido para preservar links. O rótulo no nome não é mais pendência.
> O texto abaixo é uma versão anterior e não é a especificação atual.

<details>
<summary>Consultar texto histórico - não vigente</summary>

# Relatórios do sistema

## Descrição

Este caso de uso ocorre quando o usuário autenticado deseja visualizar indicadores sobre as organizações, as comissões e os usuários do sistema. O administrador visualiza os relatórios globais e o relatório de usuários; o usuário comum visualiza apenas os relatórios das organizações e comissões das quais participa. A partir da listagem de usuários, o administrador também pode alterar o perfil de outra pessoa (promover ou rebaixar), sem deixar a plataforma sem administrador.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF10) relacionado aos relatórios de usuários, organizações e comissões.

## Autores

Usuário e Administrador

## Pré-condição

O usuário deve estar autenticado no sistema. Para o relatório de usuários e os relatórios globais, deve possuir o papel de administrador.

## Pós-condição

O usuário visualiza os indicadores calculados a partir dos dados atuais do sistema. Na alteração de perfil, o usuário escolhido passa a ter o novo papel.

## Diagrama Geral de Casos de Uso

![Diagrama de casos de uso — Relatórios](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/images/DCU-Relatorios.svg)

Notação UML (gerado com PlantUML; a fonte `.puml` está em `documentos/entrega2_Di1/Diagramas/` no repositório). Atores com nome em itálico são abstratos; seta com triângulo vazado é generalização.

O UC16 (alterar o perfil de um usuário) estende o UC15 no ponto de extensão "detalhes do usuário".


</details>
