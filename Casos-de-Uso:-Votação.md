### UC17 — Consultar votações da reunião

- **Objetivo:** ver as votações da reunião e, ao abrir uma, as opções e as contagens.
- **Atores:** Administrador; Usuário comum.
- **RF relacionado:** RF16.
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
- **Rastreabilidade:** `votacaoService.listByReuniao` e `getById`;

### UC18 — Criar votação

- **Objetivo:** gravar uma votação aberta com título e opções.
- **Atores:** Administrador; Usuário comum.
- **RF relacionado:** RF16.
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
- **Rastreabilidade:** `votacaoController.create`;

### UC19 — Registrar voto

- **Objetivo:** gravar a opção escolhida ou substituir a escolha anterior.
- **Atores:** Administrador; Usuário comum.
- **RF relacionado:** RF16. RNF44.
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
- **Rastreabilidade:** `votacaoService.vote`;

### UC20 — Encerrar votação

- **Objetivo:** impedir votos novos e trocas, mantendo o resultado.
- **Atores:** Administrador; Usuário comum.
- **RF relacionado:** RF16.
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
- **Rastreabilidade:** `votacaoService.close`;

### UC21 — Excluir votação

- **Objetivo:** remover a votação e os votos.
- **Atores:** Administrador; Usuário comum.
- **RF relacionado:** RF16.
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
- **Rastreabilidade:** `votacaoService.delete`;

<img width="402" height="336" alt="image" src="https://github.com/user-attachments/assets/af76abeb-a8f0-4ced-b6c8-bc4296226055" />
