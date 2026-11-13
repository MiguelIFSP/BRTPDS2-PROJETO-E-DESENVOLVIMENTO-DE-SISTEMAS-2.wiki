# 3I — RF17 — Histórico de reuniões em que o usuário participou

## RF17 — Histórico de reuniões em que o usuário participou

- **Status:** Parcial. O app exibe reuniões em que o usuário tem presença registrada e permite registrar entrada e saída. Porém, não filtra pelo status `REALIZADA`; portanto, pode exibir uma reunião que ainda não foi encerrada.
- **Objetivo:** permitir que o usuário consulte as reuniões já realizadas em que sua presença foi registrada.
- **Atores:** Usuário comum e Membro da comissão.
- **Regras de negócio:** RN-HIST-01 a RN-HIST-07.
- **Referências do código:**
  - App: `HistoricoReunioesScreen`, `ReuniaoCheckIn`, `reuniaoService` do app.
  - API: `reuniaoRoutes`, `requireAuth`, `reuniaoController`, `reuniaoService`, `parseId`, `handleError`.

## Descrição

Na aba de reuniões, o usuário acessa o histórico. O app chama `listMine`, recebe as reuniões relacionadas ao seu perfil e mostra as que possuem `meuRegistro`, ordenadas da mais recente para a mais antiga. Cada reunião exibe seu título, data, horário, comissão e horário de entrada.

O requisito é mostrar reuniões realizadas em que o usuário participou. No código atual, a tela verifica se há presença registrada, mas não exige que o status da reunião seja `REALIZADA`.

O registro de presença também permite confirmar a entrada em uma reunião agendada e, depois, registrar a saída. A entrada é única por usuário e reunião. Ao registrar a saída, o sistema preenche `saidaAt` e mantém `entradaAt`.

## Regras de negócio

| ID | Regra | Onde está |
|---|---|---|
| RN-HIST-01 | O histórico deve mostrar somente reuniões em que o usuário possui presença registrada. | `historico.tsx`, filtro por `meuRegistro` |
| RN-HIST-02 | O histórico deve exibir as reuniões da mais recente para a mais antiga, considerando data e horário de início. | Ordenação em `historico.tsx` |
| RN-HIST-03 | O usuário só pode registrar entrada se for membro da comissão e for o criador da reunião ou tiver convite `ACEITO`. | `checkIn` e `assertMembroDaComissao` na API |
| RN-HIST-04 | Deve existir no máximo um registro de presença por usuário e reunião. | `@@unique([reuniaoId, userId])` em `ReuniaoRegistro` |
| RN-HIST-05 | O usuário só pode registrar saída se já existir um registro de entrada. | `checkOut` na API |
| RN-HIST-06 | Uma nova entrada só pode ser registrada se a reunião estiver `AGENDADA`. | `checkIn` na API |
| RN-HIST-07 | O histórico deve mostrar reuniões com status `REALIZADA` e presença registrada pelo usuário. | Critério esperado; o filtro por status ainda não está implementado na tela |

## Atores

| Ator | Tipo | Responsabilidade | Evidência |
|---|---|---|---|
| Usuário comum | Humano | Consulta o histórico e registra entrada ou saída nas reuniões de que participa. | `historico.tsx`, `ReuniaoCheckIn` |
| Membro da comissão | Humano | Participa das reuniões da comissão e registra presença quando atende às condições de vínculo. | `assertMembroDaComissao` |

## Entradas

| Campo | Origem (tela/rota) | Tipo/formato | Obrigatório | Domínio/validação | Exemplo |
|---|---|---|---|---|---|
| `Authorization` | Cabeçalho HTTP; token do `authStore` | `Bearer <JWT>` | Sim | Validado por `requireAuth` | `Bearer <token>` |
| `reuniaoId` | Parâmetro `:id` nas rotas de entrada e saída | `Int` | Sim | Inteiro positivo; validado por `parseId` | `31` |
| `token` | App; enviado pelo `reuniaoService` | `String` | Sim | JWT válido | `jwt-teste` |

Não há corpo nem query string nas requisições de entrada e saída.

## Origem

- Tela de histórico: `sistema/better-meet/src/app/(tabs)/(reunioes)/historico.tsx`.
- Serviço do app: `reuniaoService.listMine(token)`, `checkIn(token, reuniaoId)` e `checkOut(token, reuniaoId)`.
- Rotas da API: `GET /reunioes/minhas`, `POST /reunioes/:id/entrar` e `POST /reunioes/:id/sair`.
- Componente de presença: `sistema/better-meet/src/components/ReuniaoCheckIn.tsx`.

## Pré-condições

- O usuário está autenticado.
- Para entrar na lista retornada pela API, a reunião deve ter sido criada pelo usuário ou estar associada a um convite aceito.
- Para aparecer atualmente no histórico, a reunião deve possuir um `meuRegistro` do usuário.
- Para registrar entrada ou saída, o usuário deve ser membro da comissão e ser o criador da reunião ou ter convite `ACEITO`.
- Uma nova entrada exige que a reunião esteja com status `AGENDADA`.
- Registrar saída exige que o usuário já tenha uma entrada registrada.
- Para o histórico corresponder ao requisito de reuniões encerradas, a reunião também deve estar com status `REALIZADA`; esse filtro ainda não existe na tela.

## Ação

Existem dois `reuniaoService`: o do app (`better-meet/src/services/reuniaoService.ts`) e o da API (`api/src/services/reuniaoService.ts`). No app, os métodos chamam `apiRequest`, que envia o token no cabeçalho `Authorization: Bearer <token>`. Na API, as rotas são protegidas por `requireAuth` e montadas sob `/api`.

### Consultar o histórico

1. **Aba → histórico.** O usuário acessa a tela **Histórico de reuniões**.
2. **Foco → carregamento.** Quando a tela ganha foco, `HistoricoReunioesScreen` chama `loadReunioes`.
3. **Tela → service do app.** `loadReunioes` chama `reuniaoService.listMine(token)`.
4. **Service do app → API.** O app envia `GET /api/reunioes/minhas`.
5. **Rota → controller.** `requireAuth` valida a sessão. `reuniaoController.listMine` obtém o usuário autenticado e chama `reuniaoService.listMine(userId)`.
6. **Service da API → banco.** A API busca reuniões criadas pelo usuário ou associadas a um convite aceito e inclui o registro de presença do usuário em `meuRegistro`.
7. **Resposta → tela.** A API responde `200`. A tela mantém as reuniões que têm `meuRegistro` e as ordena por data e horário, em ordem decrescente.
8. **Exibição.** A tela apresenta o título, a data, o horário, a comissão e o horário de entrada. Se não houver reuniões com registro de presença, mostra “Você ainda não participou de nenhuma reunião.”
9. **Atualização manual.** Ao atualizar a lista, o app chama `listMine` novamente.

### Registrar entrada

1. **Botão → `handleCheckIn`.** O usuário toca em **Entrar na Reunião** numa reunião agendada.
2. **Componente → service do app.** `ReuniaoCheckIn` chama `reuniaoService.checkIn(token, reuniaoId)`.
3. **Service do app → API.** O app envia `POST /api/reunioes/:id/entrar`.
4. **Rota → controller.** `requireAuth` valida a sessão. O controller valida o id com `parseId` e chama `reuniaoService.checkIn(userId, reuniaoId)`.
5. **Validação do vínculo.** A API verifica se a reunião existe, se o usuário faz parte da comissão e se ele é o criador ou tem convite `ACEITO`.
6. **Verificação de duplicidade.** Se já existir um registro de presença, a API retorna o registro existente sem criar outro.
7. **Criação do registro.** Se não existir registro, a API verifica se a reunião está `AGENDADA` e cria `ReuniaoRegistro`, preenchendo `entradaAt`.
8. **Resposta → tela.** Na primeira entrada, a API responde `201`; se a presença já estava registrada, responde `200`. A tela atualiza a presença e deixa de oferecer uma nova entrada.

### Registrar saída

1. **Botão → `handleCheckOut`.** O usuário toca em **Registrar saída** depois de registrar a entrada.
2. **Componente → service do app.** `ReuniaoCheckIn` chama `reuniaoService.checkOut(token, reuniaoId)`.
3. **Service do app → API.** O app envia `POST /api/reunioes/:id/sair`.
4. **Rota → controller.** `requireAuth` valida a sessão. O controller valida o id e chama `reuniaoService.checkOut(userId, reuniaoId)`.
5. **Validação do registro.** A API verifica a reunião, o vínculo do usuário e se existe registro de entrada.
6. **Atualização.** Se ainda não houver saída, a API preenche `saidaAt`, preservando `entradaAt`.
7. **Resposta → tela.** A tela mostra **Saída registrada** e remove a ação de registrar saída.

**Caminho de erro.** A API responde com erro para id inválido, falta de autenticação ou vínculo, reunião inexistente, entrada não permitida ou tentativa de saída sem entrada. No app, as falhas de check-in e check-out são reportadas por `monitoringService.reportRequestFailure` e exibidas no `FeedbackBanner`. Falhas ao carregar o histórico também são apresentadas na tela.

## Saída

| Situação | Status/resposta | Campos de retorno | Comportamento visual |
|---|---|---|---|
| Histórico carregado | `200` | Lista de reuniões relacionadas ao usuário, com `meuRegistro` quando houver | A tela filtra por presença e ordena por data e horário |
| Histórico sem registros de presença | `200` | Lista sem reuniões com `meuRegistro` | Mostra “Você ainda não participou de nenhuma reunião.” |
| Entrada registrada pela primeira vez | `201` | `registro`, `jaRegistrado: false`, `message` | Mostra presença ativa |
| Entrada já registrada | `200` | Registro existente e `jaRegistrado: true` | Mantém a presença já registrada |
| Saída registrada | `200` | Registro atualizado com `saidaAt` e `jaRegistrado: false` | Mostra **Saída registrada** |
| Saída já registrada | `200` | Registro existente e `jaRegistrado: true` | Mantém o estado de saída registrada |
| Id inválido | `400` | `{ error }` | Exibe mensagem de erro |
| Sem token ou token inválido | `401` | `{ error }` | Exibe mensagem de erro |
| Sem vínculo necessário | `403` | `{ error }` | Exibe mensagem de erro |
| Reunião inexistente | `404` | `{ error }` | Exibe mensagem de erro |
| Nova entrada em reunião que não está `AGENDADA` | `409` | `{ error }` | Exibe mensagem de erro |
| Saída sem entrada registrada | `409` | `{ error }` | Exibe “Registre sua entrada antes de sair da reunião.” |
| Falha de rede | Sem resposta HTTP; `ApiError` com status 0 | Mensagem de falha de conexão | Exibe erro no app |

## Destino

| Banco | Tabela/modelo | Operação | Campos relevantes | Vínculos |
|---|---|---|---|---|
| MySQL via Prisma | `Reuniao` | Consulta | `id`, `titulo`, `data`, `horaInicio`, `horaFim`, `status`, `criadoPorUserId` | Relacionada a `ReuniaoRegistro` |
| MySQL via Prisma | `ReuniaoRegistro` | `create`, `findUnique`, `updateMany` | `reuniaoId`, `userId`, `entradaAt`, `saidaAt` | Chave única `reuniaoId_userId`; FK para `Reuniao` e `User` |

Não há uma tabela separada para o histórico. Ele é composto pelas reuniões e pelos registros de presença associados.

## Fluxos alternativos e exceções

- **1a:** sem `token` no app, o histórico não chama a API.
- **6a:** se não houver reuniões com presença registrada, a tela mostra a mensagem de lista vazia.
- **7a:** a tela atual não filtra pelo status `REALIZADA`; uma reunião com presença registrada pode aparecer mesmo sem estar encerrada.
- **7b:** a API retorna as reuniões em ordem crescente de data, e a tela as reordena da mais recente para a mais antiga.
- **6a — entrada:** se o usuário repetir a entrada, a API retorna o registro existente com `jaRegistrado: true`, sem duplicar.
- **7a — entrada:** se a reunião não estiver `AGENDADA` e não houver entrada anterior, a API responde `409`.
- **5a — saída:** se o usuário tentar sair sem entrada registrada, a API responde `409`.
- **6a — saída:** se a saída já estiver registrada, a API devolve o registro sem atualizá-lo novamente.
- **Falha de rede:** o app exibe uma mensagem de erro e mantém os dados que já estavam carregados.

## Pós-condições

- O usuário consulta as reuniões em que sua presença foi registrada.
- Para que o histórico corresponda estritamente ao requisito de reuniões encerradas, a tela deve filtrar por `status === 'REALIZADA'`, além de verificar `meuRegistro`.
- A entrada fica persistida em `ReuniaoRegistro.entradaAt`.
- Existe no máximo um registro por usuário e reunião.
- Ao registrar a saída, `saidaAt` é preenchido sem apagar `entradaAt`.
- O check-in e o check-out não alteram o status da reunião.

## Efeitos colaterais

- Registrar entrada ou saída altera somente o registro de presença.
- Check-in e check-out não alteram a comissão, os convites ou a ata.
- O fluxo não envia e-mails nem notificações específicas.
- Os registros de presença são mantidos depois da saída do usuário.

## Diagramas e testes relacionados

### Diagrama de casos de uso

O diagrama relaciona os atores **Usuário comum** e **Membro da comissão** às ações de consultar histórico, registrar entrada e registrar saída.

### Diagrama de sequência

O diagrama representa a consulta por `listMine` e os fluxos de check-in e check-out entre a tela, o serviço do app, a API e o banco de dados.

### Testes relevantes

| ID | Cenário | Arquivo | Status |
|---|---|---|---|
| CT-HIST-01 | Retorno das reuniões e do registro de presença do usuário | `sistema/api/tests/reuniaoCheckIn.test.mjs` | Parcial |
| CT-HIST-02 | Registrar entrada e impedir duplicidade | `sistema/api/tests/reuniaoCheckIn.test.mjs` | Parcial |
| CT-HIST-03 | Registrar entrada e saída pelo componente | `sistema/better-meet/src/components/__tests__/ReuniaoCheckIn.test.tsx` | Parcial |

## Divergências encontradas

| Item | Comportamento esperado | Código atual | Situação |
|---|---|---|---|
| Histórico de reuniões encerradas | Mostrar reuniões `REALIZADA` com presença do usuário | A tela filtra apenas por `meuRegistro` | Parcial; falta filtro por status |
| Ordem do histórico | Mais recentes primeiro | A tela ordena por data e horário em ordem decrescente | Atendido |
| Presença duplicada | Uma entrada por pessoa e reunião | Chave única `reuniaoId_userId` e consulta do registro existente | Atendido |
| Nova entrada | Aceita somente reunião `AGENDADA` | A API valida o status antes de criar a entrada | Atendido |
| Saída | Só pode ocorrer após uma entrada | A API valida a existência do registro antes de preencher `saidaAt` | Atendido |

## Casos de uso

### UC01 — Consultar histórico de reuniões

- **Objetivo:** visualizar reuniões realizadas em que o usuário registrou presença.
- **Atores:** Usuário comum; Membro da comissão.
- **Gatilho:** abrir a tela de histórico.
- **Entradas:** `Authorization`.
- **Pré-condições:** usuário autenticado e registro de presença associado às reuniões exibidas.
- **Fluxo principal:**
  1. O app chama `listMine`.
  2. A API retorna reuniões relacionadas ao usuário e o respectivo `meuRegistro`.
  3. A tela filtra as reuniões com presença registrada e ordena os resultados por data e horário.
  4. Para corresponder ao requisito de reuniões encerradas, a tela também deve filtrar pelo status `REALIZADA`.
- **Fluxos alternativos e erros:** lista vazia mostra “Você ainda não participou de nenhuma reunião.”; falhas de autenticação ou de rede são apresentadas ao usuário.
- **Pós-condições:** o usuário visualiza as reuniões realizadas em que sua presença foi registrada.
- **Rastreabilidade:** `HistoricoReunioesScreen` e `reuniaoService.listMine`.

### UC02 — Registrar entrada

- **Objetivo:** registrar a presença do usuário em uma reunião.
- **Atores:** Usuário comum; Membro da comissão.
- **Gatilho:** tocar em **Entrar na Reunião**.
- **Entradas:** `reuniaoId`; `Authorization`.
- **Pré-condições:** usuário autenticado; reunião existente; vínculo válido com a comissão e com a reunião; status `AGENDADA`.
- **Fluxo principal:**
  1. O app chama `checkIn`.
  2. A API valida a reunião e o vínculo do usuário.
  3. A API cria `ReuniaoRegistro` e preenche `entradaAt`.
- **Fluxos alternativos e erros:** 403 sem vínculo; 404 se a reunião não existir; 409 se a reunião não estiver `AGENDADA`. Se já houver entrada, a API retorna o registro sem duplicá-lo.
- **Pós-condições:** presença registrada uma única vez para o usuário e a reunião.
- **Rastreabilidade:** `ReuniaoCheckIn` e `reuniaoService.checkIn`.

### UC03 — Registrar saída

- **Objetivo:** registrar a saída do usuário após a entrada.
- **Atores:** Usuário comum; Membro da comissão.
- **Gatilho:** tocar em **Registrar saída**.
- **Entradas:** `reuniaoId`; `Authorization`.
- **Pré-condições:** usuário autenticado e entrada registrada.
- **Fluxo principal:**
  1. O app chama `checkOut`.
  2. A API valida o vínculo do usuário e localiza o registro de presença.
  3. A API preenche `saidaAt`, preservando `entradaAt`.
- **Fluxos alternativos e erros:** 403 sem vínculo; 404 se a reunião não existir; 409 se não houver entrada. Se a saída já estiver registrada, a API retorna o registro existente.
- **Pós-condições:** a saída fica registrada sem remover a presença do histórico.
- **Rastreabilidade:** `ReuniaoCheckIn` e `reuniaoService.checkOut`.

## Conclusão

O RF17 cobre a consulta das reuniões em que o usuário registrou presença e as operações de entrada e saída que alimentam esse histórico. A persistência usa `ReuniaoRegistro`, relacionado a `Reuniao` e `User`. Para exibir somente reuniões realizadas, é necessário acrescentar à tela o filtro `status === 'REALIZADA'`, além do filtro existente por `meuRegistro`.