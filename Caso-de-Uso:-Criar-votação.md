# UC22 — Criar votação

- **Objetivo:** gravar uma votação aberta com título e opções.
- **Atores:** Administrador; Usuário comum.
- **RF relacionado:** RF17.
- **Gatilho:** toque em **Nova votação** e depois em **Criar votação**.
- **Entradas:** `titulo`; `opcoes`; `id` da reunião; `Authorization`.
- **Pré-condições (deste UC):** na API, `podeGerir`. Na tela, além disso, a reunião não pode estar histórica, porque senão o botão não é renderizado.
- **Fluxo principal:**
  1. O modal valida `votacaoSchema`.
  2. O app envia `POST /api/reunioes/:id/votacoes`.
  3. `votacaoService.create` grava a votação e as opções.
  4. A API responde 201 e o banner mostra "Votação criada."
- **Fluxos alternativos e erros:** validação local não chama a API. API 400, 401, 403 ou 404 mostra o banner e não fecha o modal com sucesso.
- **Pós-condições (deste UC):** uma `Votacao` com `encerrada` falso e as opções na ordem digitada.
- **Relações UML:** só as associações com os dois atores.
- **Rastreabilidade:** `votacaoController.create`; CT-RF17-01 e CT-RF17-02.

## Auditoria da ficha

| Elipse do diagrama | Ficha | Pré-condições | Pós-condições | Fluxos e erros | Verificado no código |
|---|---|---|---|---|---|
| UC22 — Criar votação | Ficha acima | Sim | Sim | Sim | Sim |

## Diagrama de casos de uso

![Diagrama de casos de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/images/DCU-Votacoes.svg)
