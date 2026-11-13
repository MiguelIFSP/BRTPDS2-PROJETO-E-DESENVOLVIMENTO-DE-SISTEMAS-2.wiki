3I — RF17 — Histórico de reuniões em que o usuário participou
RF17 — Histórico de reuniões em que o usuário participou

Status: Parcial. O app lista reuniões com presença registrada e permite registrar entrada e saída. Porém, a tela não filtra pelo status REALIZADA; por isso, no código atual, também pode exibir uma reunião com presença registrada que ainda não foi encerrada.
Objetivo: permitir que o usuário consulte as reuniões em que registrou presença e veja quando entrou; nas reuniões em andamento, permitir registrar a saída.
Atores: Usuário comum; Membro da comissão.
Regras de negócio: RN-HIST-01 a RN-HIST-06.
Referências do código:
App: HistoricoReunioesScreen, ReuniaoCheckIn, reuniaoService do app.
API: reuniaoRoutes, requireAuth, reuniaoController, reuniaoService, parseId, handleError.
Descrição
Na aba de reuniões, o usuário acessa o histórico. O app carrega as reuniões relacionadas ao perfil por meio de listMine e exibe somente aquelas que têm meuRegistro, ordenadas da mais recente para a mais antiga. Cada item mostra o título, a data, o horário e o horário em que a presença foi registrada.

O histórico esperado contém reuniões já realizadas das quais o usuário participou. Contudo, a implementação atual filtra pela existência de presença, mas não exige que status seja REALIZADA.

O usuário também pode registrar entrada em uma reunião agendada e, depois de entrar, registrar a saída. A entrada é única por usuário e reunião; a saída preenche saidaAt sem apagar entradaAt.

Regras de negócio
ID	Regra	Onde está
RN-HIST-01	O histórico deve mostrar somente reuniões em que o usuário possui presença registrada.	historico.tsx, filtro por meuRegistro
RN-HIST-02	O histórico deve exibir as reuniões da mais recente para a mais antiga, considerando data e horário de início.	historico.tsx
RN-HIST-03	O usuário só pode registrar entrada se for membro da comissão e for o criador da reunião ou tiver convite aceito.	checkIn e assertMembroDaComissao na API
RN-HIST-04	Deve existir no máximo um registro de presença por usuário e reunião.	Chave única reuniaoId_userId em ReuniaoRegistro
RN-HIST-05	O usuário só pode registrar saída se já existir um registro de entrada.	checkOut na API
RN-HIST-06	Uma nova entrada só pode ser registrada se a reunião estiver AGENDADA.	checkIn na API
RN-HIST-07	O histórico de reuniões encerradas deve exibir somente reuniões com status REALIZADA e presença registrada pelo usuário.	Critério esperado; o filtro por status ainda não está na tela atual
Atores
Ator	Tipo	Responsabilidade	Evidência
Usuário comum	Humano	Consulta seu histórico e registra entrada ou saída nas reuniões de que participa.	historico.tsx, ReuniaoCheckIn
Membro da comissão	Humano	Participa das reuniões da comissão e pode registrar presença quando atende às condições de vínculo.	assertMembroDaComissao
Entradas
Campo	Origem (tela/rota)	Tipo/formato	Obrigatório	Domínio/validação	Exemplo
Authorization	Cabeçalho HTTP; token do authStore	Bearer <JWT>	Sim	Validado por requireAuth	Bearer <token>
reuniaoId	Parâmetro :id nas rotas de entrada e saída	Int	Sim	Inteiro positivo; validado por parseId	31
token	App; enviado pelo reuniaoService	String	Sim	JWT válido	jwt-teste
Não há corpo nem query string nas requisições de entrada e saída.

Origem
Tela de histórico: sistema/better-meet/src/app/(tabs)/(reunioes)/historico.tsx.
Serviço do app: reuniaoService.listMine(token), checkIn(token, reuniaoId) e checkOut(token, reuniaoId).
Rotas da API:
GET /reunioes/minhas
POST /reunioes/:id/entrar
POST /reunioes/:id/sair
Componente de presença: sistema/better-meet/src/components/ReuniaoCheckIn.tsx.
Pré-condições
O usuário está autenticado.
Para o histórico, a API retorna reuniões criadas pelo usuário ou para as quais ele tem convite aceito; a tela exibe somente aquelas que também possuem meuRegistro.
Para registrar entrada ou saída, o usuário deve ser membro da comissão da reunião e ser seu criador ou ter convite aceito.
Para uma nova entrada, a reunião deve estar com status AGENDADA.
Para registrar saída, o usuário deve possuir um registro de entrada.
Ação
As rotas são protegidas por requireAuth. O server.ts monta o roteador da API em /api.

Consultar o histórico
O usuário abre a tela Histórico de reuniões.
A tela chama reuniaoService.listMine(token).
O app envia GET /api/reunioes/minhas.
A rota executa requireAuth e chama reuniaoController.listMine.
O controller obtém o usuário autenticado e chama reuniaoService.listMine(userId).
A API busca as reuniões criadas pelo usuário ou associadas a um convite aceito e inclui meuRegistro.
A tela filtra reuniões com meuRegistro e as ordena por data e horário, da mais recente para a mais antiga.
O app exibe os dados da reunião e o horário de entrada registrado.
Registrar entrada
O usuário toca em Entrar na Reunião numa reunião agendada.
ReuniaoCheckIn chama reuniaoService.checkIn(token, reuniaoId).
O app envia POST /api/reunioes/:id/entrar.
A API valida o identificador, verifica a reunião e valida o vínculo do usuário com a comissão e com a reunião.
Se já existir um registro, a API o devolve sem criar outro.
Se não existir registro, a API verifica se a reunião está AGENDADA e cria ReuniaoRegistro, preenchendo entradaAt.
A tela atualiza a presença e deixa de oferecer uma nova entrada.
Registrar saída
O usuário toca em Registrar saída após ter registrado a entrada.
ReuniaoCheckIn chama reuniaoService.checkOut(token, reuniaoId).
O app envia POST /api/reunioes/:id/sair.
A API valida a reunião e o vínculo do usuário e procura o registro de presença.
Se ainda não houver saída, a API preenche saidaAt, preservando entradaAt.
A tela passa a mostrar Saída registrada e remove a ação de registrar saída.
Saída
Situação	Status/resposta	Comportamento
Histórico carregado	200	A API retorna reuniões relacionadas ao usuário; a tela filtra as que têm meuRegistro.
Histórico sem registros de presença	200	A tela mostra “Você ainda não participou de nenhuma reunião.”
Entrada registrada pela primeira vez	201	Retorna o registro e a mensagem “Presença confirmada.”
Entrada já registrada	200	Retorna o registro existente com jaRegistrado: true; não cria outra linha.
Saída registrada	200	Retorna o registro atualizado com saidaAt.
Saída já registrada	200	Retorna o registro existente com jaRegistrado: true.
Usuário não autenticado ou token inválido	401	A API rejeita a requisição.
Usuário sem vínculo necessário	403	A API rejeita a operação.
Reunião não encontrada	404	A API informa que a reunião não existe.
Reunião não está AGENDADA e não há entrada anterior	409	A API rejeita uma nova entrada.
Tentativa de saída sem entrada registrada	409	A API informa: “Registre sua entrada antes de sair da reunião.”
Falha de rede	Sem resposta HTTP	O app exibe uma mensagem de erro.
Destino
Banco	Tabela/modelo	Operação	Campos relevantes	Vínculos
MySQL (via Prisma)	Reuniao	Consulta	id, titulo, data, horaInicio, horaFim, status, criadoPorUserId	Relacionada a ReuniaoRegistro
MySQL (via Prisma)	ReuniaoRegistro	create, findUnique, updateMany	reuniaoId, userId, entradaAt, saidaAt	Chave única reuniaoId_userId; relaciona reunião e usuário
MySQL (via Prisma)	User	Consulta relacionada ao registro	id, name	Relacionado a ReuniaoRegistro
Fluxos alternativos e exceções
1a: sem token, a tela não carrega a lista e exibe o estado vazio do histórico.
6a: se não houver reuniões com registro de presença, a tela mostra “Você ainda não participou de nenhuma reunião.”
6b: a tela atual não filtra reuniões pelo status REALIZADA; uma reunião com meuRegistro pode aparecer mesmo sem estar encerrada.
6c: a API ordena as reuniões da listagem em ordem crescente, mas a tela do histórico reordena os resultados em ordem decrescente.
5a — entrada: se o usuário repetir a entrada, a API retorna o registro existente e jaRegistrado: true.
6a — entrada: se a reunião não estiver AGENDADA e ainda não houver registro, a API responde 409.
5a — saída: se o usuário tentar sair sem registro de entrada, a API responde 409.
5b — saída: se a saída já estiver registrada, a API retorna o registro sem atualizá-lo novamente.
Pós-condições
O usuário consegue consultar as reuniões em que sua presença está registrada.
A entrada fica persistida em ReuniaoRegistro.entradaAt.
Existe no máximo um registro por usuário e reunião.
Ao registrar a saída, saidaAt é preenchido sem apagar entradaAt.
Para que o histórico corresponda estritamente a reuniões encerradas, a tela deve filtrar por status === 'REALIZADA', além de verificar meuRegistro.
Efeitos colaterais
Registrar entrada ou saída altera somente o registro de presença.
A entrada e a saída não alteram o status da reunião.
O check-in e o check-out não enviam e-mail nem notificações específicas.
Os registros de presença não são apagados ao registrar a saída.
Testes relevantes
ID	Cenário	Arquivo	Status
CT-HIST-01	Exibição da lista de reuniões com registro de presença	sistema/better-meet/src/components/__tests__/ReunioesData.test.tsx	Parcial
CT-HIST-02	Registrar entrada e impedir duplicação	sistema/api/tests/reuniaoCheckIn.test.mjs	Parcial
CT-HIST-03	Registrar entrada e saída pela tela	sistema/better-meet/src/components/__tests__/ReuniaoCheckIn.test.tsx	Parcial
Divergências encontradas
Item	Comportamento esperado	Código atual	Situação
Histórico de reuniões encerradas	Mostrar somente reuniões REALIZADA com presença do usuário	A tela filtra somente por meuRegistro	Parcial; falta filtro pelo status
Ordem do histórico	Mais recentes primeiro	A tela ordena por data e horário em ordem decrescente	Atendido
Presença duplicada	Uma entrada por pessoa e reunião	Chave única reuniaoId_userId e verificação no serviço	Atendido
Nova entrada	Aceita apenas reunião AGENDADA	A API verifica o status antes de criar a entrada	Atendido
Saída	Só pode ocorrer após uma entrada	A API verifica o registro antes de preencher saidaAt	Atendido
Casos de uso
UC01 — Consultar histórico de reuniões
Objetivo: visualizar reuniões em que o usuário registrou presença.
Atores: Usuário comum; Membro da comissão.
Gatilho: abrir a tela de histórico.
Entradas: Authorization.
Pré-condições: usuário autenticado.
Fluxo principal:
O app chama listMine.
A API retorna as reuniões relacionadas ao usuário com meuRegistro.
A tela exibe as reuniões que possuem presença registrada, em ordem decrescente de data e horário.
Fluxos alternativos e erros: lista vazia mostra “Você ainda não participou de nenhuma reunião.”; erros de autenticação ou de rede são apresentados ao usuário.
Pós-condições: o usuário visualiza as reuniões em que registrou presença.
Rastreabilidade: HistoricoReunioesScreen e reuniaoService.listMine.
UC02 — Registrar entrada
Objetivo: registrar a presença do usuário em uma reunião.
Atores: Usuário comum; Membro da comissão.
Gatilho: tocar em Entrar na Reunião.
Entradas: reuniaoId; Authorization.
Pré-condições: usuário autenticado; vínculo válido com a reunião; reunião AGENDADA.
Fluxo principal:
O app chama checkIn.
A API valida a reunião e o vínculo do usuário.
A API cria ReuniaoRegistro com entradaAt.
Fluxos alternativos e erros: 403 sem vínculo; 404 se a reunião não existir; 409 se não estiver AGENDADA. Se a entrada já existir, a API retorna o registro sem duplicá-lo.
Pós-condições: presença registrada uma única vez.
Rastreabilidade: ReuniaoCheckIn e reuniaoService.checkIn.
UC03 — Registrar saída
Objetivo: registrar a saída do usuário após a entrada.
Atores: Usuário comum; Membro da comissão.
Gatilho: tocar em Registrar saída.
Entradas: reuniaoId; Authorization.
Pré-condições: usuário autenticado; entrada registrada.
Fluxo principal:
O app chama checkOut.
A API valida o vínculo e localiza o registro de presença.
A API preenche saidaAt.
Fluxos alternativos e erros: 403 sem vínculo; 404 se a reunião não existir; 409 se não houver entrada. Se a saída já estiver registrada, a API devolve o registro existente.
Pós-condições: presença encerrada, mantendo o horário de entrada.
Rastreabilidade: ReuniaoCheckIn e reuniaoService.checkOut.
Conclusão
O RF17 cobre a consulta do hist