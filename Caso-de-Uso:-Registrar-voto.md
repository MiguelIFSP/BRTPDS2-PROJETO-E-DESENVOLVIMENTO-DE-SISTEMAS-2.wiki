# UC23 — Registrar voto

- **Objetivo:** gravar a opção escolhida ou substituir a escolha anterior.
- **Atores:** Administrador; Usuário comum.
- **RF relacionado:** RF17. RNF46.
- **Gatilho:** toque numa opção, ou toque em **Trocar voto** e depois noutra opção.
- **Entradas:** `opcaoId`; `id` da votação; `Authorization`.
- **Pré-condições (deste UC):** a pessoa participa da reunião; a votação existe e não está encerrada; a opção pertence a essa votação.
- **Fluxo principal:**
  1. `VotacaoDetalheScreen.handleVote` chama `votacaoService.vote`.
  2. A API faz `upsert` em `VotacaoVoto`.
  3. A resposta 200 atualiza as barras.
- **Fluxos alternativos e erros:** 403 se não participa; 409 se encerrada; 400 se a opção não é da votação. Tocar de novo na própria opção, no modo de troca, não chama a API.
- **Pós-condições (deste UC):** uma linha por pessoa. Troca altera só `opcaoId`.
- **Relações UML:** só as associações com os dois atores.
- **Rastreabilidade:** `votacaoService.vote`; .

## Auditoria da ficha

| Elipse do diagrama | Ficha | Pré-condições | Pós-condições | Fluxos e erros | Verificado no código |
|---|---|---|---|---|---|
| UC23 — Registrar voto | Ficha acima | Sim | Sim | Sim | Sim |

## Diagrama de casos de uso

![Diagrama de casos de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/images/DCU-Votacoes.svg)
