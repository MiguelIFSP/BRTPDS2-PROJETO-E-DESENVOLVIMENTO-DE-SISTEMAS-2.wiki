# UC24 — Encerrar votação

- **Objetivo:** impedir votos novos e trocas, mantendo o resultado.
- **Atores:** Administrador; Usuário comum.
- **RF relacionado:** RF17.
- **Gatilho:** toque em **Encerrar votação** e confirmação.
- **Entradas:** `id` da votação; `Authorization`. Sem corpo.
- **Pré-condições (deste UC):** `podeGerir` na API. O botão só aparece se a resposta do detalhe tiver `podeGerir` e `encerrada` falso.
- **Fluxo principal:**
  1. O diálogo chama `close`.
  2. `votacao.update` grava `encerrada: true`.
  3. O banner mostra "Votação encerrada."
- **Fluxos alternativos e erros:** 403 se a pessoa não gerencia. Encerrar de novo, por chamada direta, responde 200.
- **Pós-condições (deste UC):** `encerrada` verdadeiro; votos conservados; `POST /voto` passa a responder 409.
- **Relações UML:** só as associações com os dois atores.
- **Rastreabilidade:** `votacaoService.close`; .

## Auditoria da ficha

| Elipse do diagrama | Ficha | Pré-condições | Pós-condições | Fluxos e erros | Verificado no código |
|---|---|---|---|---|---|
| UC24 — Encerrar votação | Ficha acima | Sim | Sim | Sim | Sim |

## Diagrama de casos de uso

![Diagrama de casos de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/images/DCU-Votacoes.svg)
