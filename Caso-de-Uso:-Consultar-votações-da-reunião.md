# UC21 — Consultar votações da reunião

- **Objetivo:** ver as votações da reunião e, ao abrir uma, as opções e as contagens.
- **Atores:** Administrador; Usuário comum.
- **RF relacionado:** RF17.
- **Gatilho:** a página da reunião ganha foco, ou o ator toca num card.
- **Entradas:** `Authorization`; `id` da reunião; `id` da votação no segundo passo.
- **Pré-condições (deste UC):** conta autenticada; a pessoa é Administrador, criador da reunião ou convidado com status `ACEITO`.
- **Fluxo principal:**
  1. `VotacoesDaReuniao` chama `votacaoService.listByReuniao`.
  2. A API responde 200 com os resumos.
  3. O ator toca no card e a tela chama `getById`.
  4. A API responde 200. Se `podeGerir`, cada opção traz `votantes`.
- **Fluxos alternativos e erros:** 401, 403 e 404 da tabela de Saída. Lista vazia mostra "Nenhuma votação nesta reunião."
- **Pós-condições (deste UC):** nenhuma gravação.
- **Relações UML:** só as associações com os dois atores.
- **Rastreabilidade:** `votacaoService.listByReuniao` e `getById`; .

## Auditoria da ficha

| Elipse do diagrama | Ficha | Pré-condições | Pós-condições | Fluxos e erros | Verificado no código |
|---|---|---|---|---|---|
| UC21 — Consultar votações da reunião | Ficha acima | Sim | Sim | Sim | Sim |

## Diagrama de casos de uso

![Diagrama de casos de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/images/DCU-Votacoes.svg)
