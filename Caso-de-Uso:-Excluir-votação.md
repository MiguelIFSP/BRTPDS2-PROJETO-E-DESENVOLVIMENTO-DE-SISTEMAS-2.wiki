# UC25 — Excluir votação

- **Objetivo:** remover a votação e os votos.
- **Atores:** Administrador; Usuário comum.
- **RF relacionado:** RF17.
- **Gatilho:** toque em **Excluir votação** e confirmação.
- **Entradas:** `id` da votação; `Authorization`.
- **Pré-condições (deste UC):** `podeGerir` na API.
- **Fluxo principal:**
  1. A tela chama `delete`.
  2. A API apaga a `Votacao`. Opções e votos saem por `ON DELETE CASCADE`.
  3. A API responde 200 e a tela volta.
- **Fluxos alternativos e erros:** 403 se a pessoa não gerencia. 404 se a votação não existe.
- **Pós-condições (deste UC):** não restam linhas dessa votação em `Votacao`, `VotacaoOpcao` nem `VotacaoVoto`.
- **Relações UML:** só as associações com os dois atores.
- **Rastreabilidade:** `votacaoService.delete`; .

| Elipse do diagrama | Ficha | Pré-condições | Pós-condições | Fluxos e erros | Verificado no código |
|---|---|---|---|---|---|
| UC21 — Consultar votações da reunião | Ficha acima | Sim | Sim | Sim | Sim |
| UC22 — Criar votação | Ficha acima | Sim | Sim | Sim | Sim |
| UC23 — Registrar voto | Ficha acima | Sim | Sim | Sim | Sim |
| UC24 — Encerrar votação | Ficha acima | Sim | Sim | Sim | Sim |
| UC25 — Excluir votação | Ficha acima | Sim | Sim | Sim | Sim |

## Auditoria da ficha

| Elipse do diagrama | Ficha | Pré-condições | Pós-condições | Fluxos e erros | Verificado no código |
|---|---|---|---|---|---|
| UC25 — Excluir votação | Ficha acima | Sim | Sim | Sim | Sim |

## Diagrama de casos de uso

![Diagrama de casos de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/images/DCU-Votacoes.svg)
