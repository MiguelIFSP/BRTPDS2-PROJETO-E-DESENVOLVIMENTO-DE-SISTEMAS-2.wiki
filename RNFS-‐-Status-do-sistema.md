```text
Incremento: 1
Escopo: RNF17 a RNF29
Responsável(eis): Bruno Soares Machado
Fontes: sistema/monitoring-better-meet/src/middlewares/authMiddleware.ts; sistema/monitoring-better-meet/src/middlewares/apiKeyMiddleware.ts; sistema/monitoring-better-meet/src/jobs/healthCheckJob.ts; sistema/monitoring-better-meet/src/utils/timeZone.ts; sistema/monitoring-better-meet/src/app.ts; documentação geral de requisitos não funcionais (gerenciamento e infraestrutura).
```

# RNF17 — Consulta com sessão e registro com a chave conferida
```text
RNF17 — Consulta com sessão e registro com a chave conferida
Categoria: Externo (legal — privacidade e segurança)
Escopo: GET /api/status, GET /api/status/daily e GET /api/status/:id/history; POST /api/status; POST /api/status/report; POST /api/status/:subSystem/check; RF38, RF39, RF40, RF42 e RF43
Exigência: consultar exige sessão válida, conferida na API de dados. Registrar pela chave interna compara x-api-key em tempo constante. O relato do aplicativo e do painel usa a sessão. A checagem imediata aceita sessão ou chave. O erro do painel só entra com Role.ADMIN
Métrica/critério de aceitação: sem token, 401 "Autenticação necessária." Sessão inválida, 401 "Sessão inválida. Entre novamente." Chave ausente ou diferente, 401 "Autenticação necessária." Relato de management sem administrador, 403 "Somente administradores reportam erros do painel."
Método de verificação: inspeção de requireAuth, requireApiKey, requireAuthOrApiKey e report. Sem teste executado nesta revisão
Versões/configuração: express 5.2.1; a chave é INTERNAL_API_KEY
Evidência: safeCompare usa sha256 e timingSafeEqual; authenticate lê o perfil em GET /api/usuarios/me
```
# RNF18 — Checagem em 5 segundos, sem mascarar erro recente do aplicativo
```text
RNF18 — Checagem em 5 segundos, sem mascarar erro recente do aplicativo
Categoria: Produto (confiabilidade)
Escopo: healthCheckJob; RF41 e RF43
Exigência: cada checagem espera no máximo 5 segundos. Uma falha grava DOWN e não cancela as outras. O aplicativo só recebe OPERATIONAL automático se não houve ERROR, DOWN ou MAINTENANCE nas últimas 6 horas
Métrica/critério de aceitação: connectTimeout e AbortController usam 5000 ms. As seis checagens saem em Promise.all. hasRecentErrorReport procura ERROR, DOWN e MAINTENANCE desde agora menos 6 horas. Se achar, checkMobileBetterMeet não chama record
Método de verificação: inspeção de healthCheckJob.ts. Sem teste executado nesta revisão
Versões/configuração: node-cron; o agendamento é 0 */3 * * *, no relógio do processo
Evidência: HEALTH_CHECK_TIMEOUT_MS = 5000; CHECK_INTERVAL_MS = 6 horas; recordDown grava texto fixo e manda o erro bruto só para o log
```
# RNF19 — O dia do status é o de Brasília
```text
RNF19 — O dia do status é o de Brasília
Categoria: Produto (usabilidade)
Escopo: getDaily e getHistory; RF39 e RF40
Exigência: o dia do relatório e o dia do histórico usam America/Sao_Paulo. O horário gravado continua em UTC
Métrica/critério de aceitação: sem data, o relatório usa localDateKey de agora. O intervalo de cada dia vai de startOfLocalDay até o início do dia seguinte nesse fuso. Uma checagem às 22h de Brasília entra no dia de Brasília, mesmo quando UTC já virou o dia
Método de verificação: inspeção de timeZone.ts e statusCheckService. Sem teste executado nesta revisão
Versões/configuração: APP_TIME_ZONE = America/Sao_Paulo
Evidência: localDateKey e startOfLocalDay formatam com timeZone America/Sao_Paulo
```
# RNF20 — Lista de subsistemas autorizados
```text
RNF20 — Lista de subsistemas autorizados
Categoria: Produto (segurança)
Escopo: API de Gestão; operações de controle via PM2 e Docker
Exigência: Somente nomes previamente autorizados podem ser utilizados nas operações de gerenciamento. Valores recebidos no corpo ou nos parâmetros da requisição não podem ser interpretados como comandos arbitrários.
Métrica/critério de aceitação: 100% dos nomes fora da lista devem ser rejeitados sem execução de comandos.
Método de verificação: Testar nomes válidos, desconhecidos e entradas com caracteres de comando; verificar que entradas inválidas não acionam PM2 ou Docker. Sem teste executado nesta revisão.
Versões/configuração: Lista: api, monitoring, management, database, monitoring-database.
Evidência: A documentação geral descreve uma lista fixa de subsistemas. Implementação não conferida nesta revisão.
```
# RNF21 — Autorização por papel
```text
RNF21 — Autorização por papel
Categoria: Produto (segurança)
Escopo: API de Gestão; start, stop e restart
Exigência: As operações de controle exigem JWT válido e role ADMIN.
Métrica/critério de aceitação: Usuário autenticado sem papel ADMIN recebe HTTP 403; tokens inválidos não autorizam operações.
Método de verificação: Testar operações com administrador, usuário comum e token inválido. Verificar também o comportamento após rebaixamento de administrador. Sem teste executado nesta revisão.
Versões/configuração: JWT com validade de 7 dias, conforme documentação.
Evidência: A documentação informa que a API de Gestão lê o papel do token. Limitação: um administrador rebaixado pode conservar acesso até a expiração do token. Implementação não conferida nesta revisão.
```
# RNF22 — Resposta antes de interromper a API de Gestão
```text
RNF22 — Resposta antes de interromper a API de Gestão
Categoria: Produto (confiabilidade)
Escopo: API de Gestão; interrupção ou reinicialização do próprio serviço
Exigência: Ao interromper ou reiniciar a si própria, a API deve enviar a resposta HTTP antes de executar o comando.
Métrica/critério de aceitação: A resposta HTTP 202 deve ser recebida antes da interrupção da conexão causada pelo comando.
Método de verificação: Executar stop e restart em ambiente de testes e verificar a ordem entre resposta e interrupção do serviço. Sem teste executado nesta revisão.
Versões/configuração: HTTP 202; integração com PM2.
Evidência: A documentação geral descreve o envio antecipado da resposta. Implementação não conferida nesta revisão.
```
# RNF23 — Ausência de banco de dados próprio
```text
RNF23 — Ausência de banco de dados próprio
Categoria: Organizacional (arquitetura)
Escopo: API de Gestão; autenticação e consulta de status
Exigência: A API de Gestão não deve manter banco de dados persistente próprio. A autenticação utiliza JWT compartilhado e a consulta de status é delegada à API de Monitoramento.
Métrica/critério de aceitação: Zero tabelas ou schemas exclusivos da API de Gestão; nenhuma dependência de um banco próprio para sua inicialização.
Método de verificação: Inspecionar dependências, configuração e infraestrutura; verificar a ausência de banco exclusivo. Sem teste executado nesta revisão.
Versões/configuração: JWT compartilhado com a Data API; API de Monitoramento.
Evidência: A documentação geral descreve a API de Gestão como serviço sem persistência própria. Implementação não conferida nesta revisão.
```
# RNF24 — Portabilidade do acesso ao Docker
```text
RNF24 — Portabilidade do acesso ao Docker
Categoria: Produto (portabilidade)
Escopo: API de Gestão; comunicação com Docker Engine
Exigência: A conexão deve selecionar automaticamente o mecanismo de acesso ao Docker conforme o sistema operacional.
Métrica/critério de aceitação: Em Windows e Linux com Docker disponível e permissões adequadas, a conexão deve funcionar sem alteração manual do endereço do Docker.
Método de verificação: Executar a conexão nos dois sistemas operacionais e verificar a seleção automática do mecanismo. Sem teste executado nesta revisão.
Versões/configuração: Named pipe no Windows; socket Unix no Linux.
Evidência: A documentação geral descreve a detecção automática do sistema operacional. Implementação não conferida nesta revisão.
```
# RNF25 — Tecnologias da API de Gestão e do painel
```text
RNF25 — Tecnologias da API de Gestão e do painel
Categoria: Organizacional (implementação)
Escopo: API de Gestão; painel administrativo web e aplicativo móvel
Exigência: A API REST deve utilizar Node.js, TypeScript e Express, com integração programática ao PM2 e ao Docker. O painel web deve utilizar React Native Web com Expo e ser disponibilizado em /admin.
Métrica/critério de aceitação: Verificar as dependências declaradas, a geração do build estático e o acesso ao painel em /admin; as operações administrativas também devem estar disponíveis no aplicativo.
Método de verificação: Inspecionar package.json, arquivos de lock e configuração de publicação; executar build e verificar acesso ao painel. Sem teste executado nesta revisão.
Versões/configuração: Node.js, TypeScript, Express, pm2, dockerode, React Native Web e Expo. SDK 58 mencionado na documentação geral; demais versões a confirmar nos manifests.
Evidência: A documentação geral identifica a stack e a rota /admin. Implementação não conferida nesta revisão.
```
# RNF26 — Setup idempotente
```text
RNF26 — Setup idempotente
Categoria: Organizacional (implantação)
Escopo: Script start-all.ps1; containers, variáveis de ambiente e bancos
Exigência: A repetição do setup não deve duplicar containers, substituir segredos válidos ou modificar schemas que já estejam sincronizados.
Métrica/critério de aceitação: Após duas execuções consecutivas sem alterações de configuração, a quantidade de containers e os segredos permanecem iguais; nenhuma migração desnecessária é aplicada.
Método de verificação: Executar o script duas vezes em ambiente de teste e comparar containers, segredos sem expor seus valores e estado das migrações. Sem teste executado nesta revisão.
Versões/configuração: PowerShell; Docker; arquivos .env; migrações da API de dados e schema de monitoramento.
Evidência: A documentação geral identifica start-all.ps1 como script de setup. Implementação não conferida nesta revisão.
```
# RNF27 — Consistência dos segredos compartilhados
```text
RNF27 — Consistência dos segredos compartilhados
Categoria: Produto (segurança)
Escopo: Configuração dos serviços; autenticação JWT e comunicação interna
Exigência: Cada segredo compartilhado deve ser gerado aleatoriamente e manter o mesmo valor entre os serviços que dependem dele. JWT_SECRET e a chave interna devem ser tratados como segredos distintos.
Métrica/critério de aceitação: Cada segredo deve ser gerado a partir de 32 bytes aleatórios; todas as cópias do mesmo segredo devem coincidir, sem exposição dos valores na verificação.
Método de verificação: Inspecionar a geração dos segredos e comparar suas configurações de forma segura em ambiente de teste. Sem teste executado nesta revisão.
Versões/configuração: JWT_SECRET; INTERNAL_API_KEY; arquivos .env; geração de 32 bytes.
Evidência: A documentação geral descreve geração aleatória e replicação dos segredos. Implementação não conferida nesta revisão.
```
# RNF28 — Restrição de reset destrutivo
```text
RNF28 — Restrição de reset destrutivo
Categoria: Produto (segurança e integridade)
Escopo: API de Gestão; painel administrativo; volumes Docker
Exigência: O reset integral dos dados não deve estar disponível por endpoint ou botão. Deve exigir acesso administrativo ao servidor e remoção explícita dos volumes.
Métrica/critério de aceitação: Nenhum endpoint ou controle da interface deve permitir reset integral; operações administrativas comuns devem preservar os volumes.
Método de verificação: Inspecionar rotas e interfaces e verificar preservação dos volumes em ambiente descartável. Sem teste executado nesta revisão.
Versões/configuração: Docker Compose; remoção explícita de volumes com docker compose down -v.
Evidência: A documentação geral descreve o reset como operação manual no servidor. Implementação não conferida nesta revisão.
```
# RNF29 — Persistência e recuperação por volumes
```text
RNF29 — Persistência e recuperação por volumes
Categoria: Produto (confiabilidade)
Escopo: Banco da aplicação e banco de monitoramento
Exigência: Os dados devem ser armazenados em volumes Docker nomeados e independentes do ciclo de vida dos containers. Deve ser possível realizar backup e restauração consistentes.
Métrica/critério de aceitação: Após recriação dos containers sem remoção dos volumes, os registros de teste permanecem disponíveis. Após restauração de backup em ambiente isolado, os registros devem corresponder ao conjunto salvo.
Método de verificação: Inserir dados de teste, recriar containers e verificar persistência; realizar backup consistente e testar restauração sem afetar produção. Sem teste executado nesta revisão.
Versões/configuração: Volumes db_better_meet_data e db_monitoring_better_meet_data.
Evidência: A documentação geral identifica os dois volumes nomeados; o procedimento de backup consistente precisa ser confirmado. Implementação não conferida nesta revisão.
```