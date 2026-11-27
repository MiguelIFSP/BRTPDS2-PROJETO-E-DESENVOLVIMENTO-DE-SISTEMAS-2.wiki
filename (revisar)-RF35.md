> **Consolidação concluída em 27/11/2026. Documento histórico.**
> Referência vigente: [RF38](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF38) a [RF43](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF43). Este endereço foi mantido para preservar links. O rótulo no nome não é mais pendência.
> O texto abaixo é uma versão anterior e não é a especificação atual.

<details>
<summary>Consultar texto histórico - não vigente</summary>

# Status do sistema e dos subsistemas

## Descrição 
Este requisito é realizado quando um usuário autenticado deseja consultar o status atual e o histórico dos subsistemas do Better Meet, e também de forma automática, quando o próprio sistema verifica periodicamente a saúde de cada subsistema. A API de Monitoramento (`monitoring-better-meet`) deve registrar cada checagem, permitir que os demais sistemas reportem o próprio status e disponibilizar essas informações ao aplicativo mobile e ao painel de gestão.

Os subsistemas monitorados são: `database` (banco da aplicação), `data-api` (API de dados), `mobile-app` (aplicativo), `monitoring-database` (banco do monitoramento), `management` (API de gestão) e `monitoring` (a própria API de monitoramento).

## Entradas
Para as consultas, o usuário deve estar autenticado com um token JWT válido e pode informar, opcionalmente, a data do relatório diário (`YYYY-MM-DD`, no fuso de Brasília; se omitida, o dia atual) ou o subsistema e a quantidade de dias do histórico. Para registrar um status, o sistema externo deve informar a chave de API interna (`x-api-key`), o nome do subsistema, o status (`OPERATIONAL`, `MAINTENANCE`, `ERROR`, `DOWN` ou `UNKNOWN`) e, opcionalmente, uma mensagem e se o erro foi bloqueante.

## Origem 
As consultas são executadas quando o usuário acessa a tela "Status do Sistema" na aba **Mais** do aplicativo (para administradores, "Status e reset do sistema") ou o painel de gestão. As checagens automáticas são executadas pelo agendador da API de Monitoramento a cada 3 horas. Os registros de status são enviados pelo aplicativo mobile e pelo painel de gestão quando capturam um erro, e pela API de Gestão ao iniciar e ao parar. A própria API de Monitoramento registra o próprio início (`OPERATIONAL`) e parada (`MAINTENANCE`) direto no seu banco. A checagem imediata é disparada pelo painel, pelo app (depois de uma ação do administrador) e pelo script de setup.

## Saída  
Para o usuário, deve ser exibido o status mais recente de cada subsistema e o histórico diário dos últimos 30 dias (quantidade de checagens, percentual de disponibilidade, último status e pior status de cada dia). O aplicativo mobile e o painel de gestão exibem os seis subsistemas. Para administradores, o app também mostra os botões de ação (RF11) e avisos quando a API de gestão ou a de monitoramento não estão operacionais. Em caso de falha, o sistema deve informar o motivo (sessão expirada, subsistema inexistente ou erro ao carregar).

## Destino  
Cada checagem ou status reportado deve ser armazenado como um novo registro na tabela `StatusCheck` do banco de monitoramento, vinculado ao subsistema na tabela `SubSystem`, que é criado automaticamente na primeira vez que reporta um status.

## Ação 
O sistema deve verificar, a cada 3 horas (00h, 03h, 06h, 09h, 12h, 15h, 18h e 21h), a saúde de cada subsistema em paralelo: conexão direta com o banco da aplicação (`SELECT 1`), chamada ao `/health` da API de dados e da API de gestão, consulta ao próprio banco de monitoramento, registro do próprio funcionamento e verificação de erros recentes do aplicativo. Cada verificação deve gravar `OPERATIONAL` ou `DOWN`, com a mensagem de erro quando houver. O sistema deve permitir que um sistema externo registre o próprio status mediante a chave de API e que uma verificação de um único subsistema seja disparada imediatamente, fora do horário agendado. Nas consultas, o sistema deve validar o token do usuário, buscar o último registro de cada subsistema e montar o histórico dia a dia, incluindo os dias sem nenhuma checagem. Os dias do histórico e do relatório diário são calculados no fuso `America/Sao_Paulo` (os horários continuam gravados em UTC), para que uma checagem feita à noite não apareça no dia seguinte.

## Pré-condição  
Para consultar, o usuário deve estar autenticado no sistema. Para registrar um status ou disparar uma checagem imediata, o sistema externo deve possuir a chave de API interna válida. A API de Monitoramento deve estar em execução.

## Pós-condição  
O histórico de status de cada subsistema deve estar atualizado e disponível para consulta, e o usuário deve visualizar o status atual e o histórico dos subsistemas aos quais tem acesso.

## Efeitos colaterais  
Caso o token esteja ausente ou inválido, a consulta não deve ser realizada e o usuário deve ser redirecionado ao login. Caso a chave de API esteja ausente ou inválida, ou o status informado não pertença aos valores permitidos, o registro não deve ser realizado. Caso um subsistema não responda em até 5 segundos, deve ser registrado como `DOWN`, sem interromper a verificação dos demais. Caso o aplicativo tenha reportado `ERROR`, `DOWN` ou `MAINTENANCE` nas últimas 6 horas, a verificação automática não deve gravar `OPERATIONAL` para ele, para não mascarar o erro. Subsistemas sem nenhuma checagem devem aparecer com status `UNKNOWN`.

## Diagrama de Sequência

> **Notação.** Cada linha de vida é um objeto no formato `:Classe`. Cada mensagem é a chamada do método real, com seus argumentos (`método(argumentos)`), e cada resposta (seta tracejada) traz o valor retornado. Requisições HTTP entre sistemas aparecem como `VERBO /rota (argumentos)` enviadas ao roteador, que então chama os métodos. Correspondência entre as classes e o código:
>
> | Classe | Arquivo |
> |---|---|
> | `StatusScreen` | `better-meet/src/app/(tabs)/mais/status.tsx` |
> | `MonitoringService` (app) | `better-meet/src/services/monitoringService.ts` |
> | `StatusRouter` | `monitoring-better-meet/src/routes/status.routes.ts` |
> | `JwtAuthGuard` / `ApiKeyGuard` | `monitoring-better-meet/src/middlewares/jwtAuth.ts` / `apiKey.ts` |
> | `StatusController` | `monitoring-better-meet/src/controllers/status.controller.ts` |
> | `StatusCheckService` | `monitoring-better-meet/src/services/statusCheck.service.ts` |
> | `HealthCheckCron` | `monitoring-better-meet/src/jobs/healthCheck.cron.ts` |
> | `TimeZone` | `monitoring-better-meet/src/utils/timeZone.ts` |
> | `PrismaClient` | cliente do Prisma do banco `monitoring` |
>
> O painel web (`management-better-meet/web`) segue as mesmas sequências do app, com a sua `DashboardScreen` e o seu `monitoringService` (mesmos nomes de método).

### UC01 — Consultar status atual

```mermaid
sequenceDiagram
    actor U as Usuário
    participant Tela as :StatusScreen
    participant MS as :MonitoringService
    participant R as :StatusRouter
    participant G as :JwtAuthGuard
    participant C as :StatusController
    participant S as :StatusCheckService
    participant P as :PrismaClient

    U->>Tela: abre a tela de status
    Tela->>Tela: loadStatus()
    Tela->>MS: getCurrentStatus(token)
    MS->>R: GET /monitoring-better-meet/status (Authorization: Bearer token)
    R->>G: jwtAuthGuard(req, res, next)
    alt token ausente ou inválido
        G--)R: res.status(401).json({ error })
        R--)MS: 401
        MS--)Tela: ApiError(401)
        Tela->>Tela: handleUnauthorized()
        Tela--)U: volta ao login
    else token válido
        G--)R: next()
        R->>C: getCurrentStatus(req, res)
        C->>S: getLatestStatus()
        S->>P: subSystem.findMany({ include: { checks: { orderBy: checkedAt desc, take: 1 } } })
        P--)S: SubSystem[]
        S--)C: { id, subSystem, status, message, checkedAt }[] (UNKNOWN se sem checagem)
        C--)R: res.json(status[])
        R--)MS: 200 status[]
        MS--)Tela: SubSystemStatus[]
        Tela--)U: exibe o status de cada subsistema
    end
```

### UC02 — Consultar relatório diário

```mermaid
sequenceDiagram
    actor Cli as Usuário Autenticado
    participant R as :StatusRouter
    participant G as :JwtAuthGuard
    participant C as :StatusController
    participant TZ as :TimeZone
    participant S as :StatusCheckService
    participant P as :PrismaClient

    Cli->>R: GET /monitoring-better-meet/status/daily?date=AAAA-MM-DD (Bearer token)
    R->>G: jwtAuthGuard(req, res, next)
    alt token inválido
        G--)R: res.status(401).json({ error })
        R--)Cli: 401
    else token válido
        G--)R: next()
        R->>C: getDailyStatusReport(req, res)
        opt date omitido
            C->>TZ: localDateKey(new Date())
            TZ--)C: dateKey de hoje (Brasília)
        end
        C->>TZ: isValidDateKey(dateKey)
        TZ--)C: boolean
        alt data inválida
            C--)R: res.status(400).json({ error })
            R--)Cli: 400
        else data válida
            C->>S: getDailyStatus(dateKey)
            S->>TZ: startOfLocalDay(dateKey)
            TZ--)S: startOfDay
            S->>TZ: startOfLocalDay(addDays(dateKey, 1))
            TZ--)S: startOfNextDay
            S->>P: subSystem.findMany({ include: { checks: { where: { checkedAt: { gte: startOfDay, lt: startOfNextDay } } } } })
            P--)S: SubSystem[] com checks do dia
            S->>S: calcula totalChecks, uptimePercentage e lastStatus
            S--)C: { date, subSystems[] }
            C--)R: res.json(relatorio)
            R--)Cli: 200 relatório do dia
        end
    end
```

### UC03 — Consultar histórico de um subsistema

```mermaid
sequenceDiagram
    actor U as Usuário
    participant Tela as :StatusScreen
    participant MS as :MonitoringService
    participant R as :StatusRouter
    participant G as :JwtAuthGuard
    participant C as :StatusController
    participant S as :StatusCheckService
    participant TZ as :TimeZone
    participant P as :PrismaClient

    U->>Tela: abre a tela de status
    loop cada subsistema exibido
        Tela->>MS: getSubSystemHistory(token, subSystemId, 30)
        MS->>R: GET /monitoring-better-meet/status/:subSystemId/history?days=30 (Bearer token)
        R->>G: jwtAuthGuard(req, res, next)
        G--)R: next() (ou 401, como no UC01)
        R->>C: getSubSystemHistory(req, res)
        alt subSystemId não numérico ou zero
            C--)R: res.status(400).json({ error })
            R--)MS: 400
        else subSystemId válido
            C->>S: getStatusHistoryBySubSystem(subSystemId, days)
            S->>P: subSystem.findUnique({ where: { id: subSystemId } })
            P--)S: SubSystem | null
            alt subsistema não existe
                S--)C: null
                C--)R: res.status(404).json({ error })
                R--)MS: 404
            else subsistema existe
                S->>TZ: localDateKey(new Date())
                TZ--)S: todayKey
                S->>TZ: addDays(todayKey, -(days - 1))
                TZ--)S: firstDayKey
                S->>P: statusCheck.findMany({ where: { subSystemId, checkedAt: { gte: startOfLocalDay(firstDayKey), lt: startOfLocalDay(addDays(todayKey, 1)) } } })
                P--)S: StatusCheck[]
                S->>S: monta um dia por data (inclusive sem checagem) e chama getWorstStatus(checks)
                S--)C: { subSystem, history[] }
                C--)R: res.json(historico)
                R--)MS: 200 histórico
                MS--)Tela: SubSystemHistory
            end
        end
    end
    Tela--)U: exibe a linha do tempo de 30 dias
```

### UC04 — Executar checagem periódica

```mermaid
sequenceDiagram
    participant Cron as :NodeCron
    participant HC as :HealthCheckCron
    participant Maria as :MariaDBConnection
    participant DA as :DataApiServer
    participant MG as :ManagementServer
    participant S as :StatusCheckService
    participant P as :PrismaClient

    Cron-)HC: callback agendado em CRON_SCHEDULE ("0 */3 * * *")
    HC->>HC: Promise.all([checagens])
    par banco da aplicação
        HC->>HC: checkAppDatabase()
        HC->>Maria: createConnection({ host, port, user, password, database, connectTimeout: 5000 })
        HC->>Maria: query("SELECT 1")
        Maria--)HC: ok / erro
        HC->>S: recordStatusCheck("database", "OPERATIONAL" | "DOWN", message?)
    and API de dados
        HC->>HC: checkDataApi()
        HC->>DA: GET /health (signal: AbortController, timeout 5000 ms)
        DA--)HC: 200 { status: "ok" } / erro
        HC->>S: recordStatusCheck("data-api", "OPERATIONAL" | "DOWN", message?)
    and API de gestão
        HC->>HC: checkManagementApi()
        HC->>MG: GET /health (timeout 5000 ms)
        MG--)HC: 200 / erro
        HC->>S: recordStatusCheck("management", "OPERATIONAL" | "DOWN", message?)
    and banco do monitoramento
        HC->>HC: checkMonitoringDatabase()
        HC->>P: $queryRaw("SELECT 1")
        P--)HC: ok / erro
        HC->>S: recordStatusCheck("monitoring-database", "OPERATIONAL" | "DOWN", message?)
    and a própria monitoring
        HC->>HC: checkSelf()
        HC->>S: recordStatusCheck("monitoring", "OPERATIONAL")
    and app mobile
        HC->>HC: checkMobileBetterMeet()
        HC->>S: hasRecentErrorReport("mobile-app", agora - CHECK_INTERVAL_MS)
        S->>P: statusCheck.findFirst({ where: { subSystemId, status: { in: [ERROR, DOWN, MAINTENANCE] }, checkedAt: { gte: since } } })
        P--)S: StatusCheck | null
        S--)HC: boolean
        alt sem erro recente (false)
            HC->>S: recordStatusCheck("mobile-app", "OPERATIONAL")
        else erro recente (true)
            HC->>HC: não grava, para não mascarar o erro
        end
    end
    Note over S,P: recordStatusCheck(subSystemName, status, message?, isBlocking) executa<br/>subSystem.upsert({ where: { name } }) e statusCheck.create({ data })
```

### UC05 — Reportar status de um subsistema

```mermaid
sequenceDiagram
    actor Sist as Sistema Externo
    participant R as :StatusRouter
    participant K as :ApiKeyGuard
    participant C as :StatusController
    participant S as :StatusCheckService
    participant P as :PrismaClient

    Note over Sist: App Mobile (reportRequestFailure), Painel web<br/>(reportManagementError) ou API de Gestão (reportStatus)
    Sist->>R: POST /monitoring-better-meet/status (x-api-key, { subSystem, status, message?, isBlocking? })
    R->>K: apiKeyGuard(req, res, next)
    K->>K: safeCompare(req.headers["x-api-key"], INTERNAL_API_KEY)
    alt chave ausente ou inválida
        K--)R: res.status(401).json({ error })
        R--)Sist: 401
    else chave válida
        K--)R: next()
        R->>C: createStatusCheck(req, res)
        alt subSystem ou status ausentes, ou status fora de StatusType
            C--)R: res.status(400).json({ error })
            R--)Sist: 400
        else dados válidos
            C->>S: recordStatusCheck(subSystem, status, message, Boolean(isBlocking))
            S->>P: subSystem.upsert({ where: { name: subSystem }, create: { name: subSystem } })
            P--)S: SubSystem
            S->>P: statusCheck.create({ data: { subSystemId, status, message, isBlocking } })
            P--)S: StatusCheck
            S--)C: StatusCheck
            C--)R: res.status(201).json(check)
            R--)Sist: 201 StatusCheck
        end
    end
```

### UC06 — Disparar checagem imediata

```mermaid
sequenceDiagram
    actor Sol as Solicitante
    participant R as :StatusRouter
    participant K as :ApiKeyGuard
    participant C as :StatusController
    participant HC as :HealthCheckCron
    participant S as :StatusCheckService
    participant P as :PrismaClient

    Note over Sol: App Mobile ou Painel web (checkSubSystemNow(subSystem))<br/>ou start-all.ps1 (Invoke-RestMethod)
    Sol->>R: POST /monitoring-better-meet/status/:subSystem/check (x-api-key)
    R->>K: apiKeyGuard(req, res, next)
    alt chave ausente ou inválida
        K--)R: res.status(401).json({ error })
        R--)Sol: 401
    else chave válida
        K--)R: next()
        R->>C: checkSubSystemNow(req, res)
        C->>HC: runSingleCheck(subSystem)
        HC->>HC: CHECKS_BY_SUBSYSTEM[subSystem]
        alt subsistema desconhecido
            HC--)C: false
            C--)R: res.status(404).json({ error })
            R--)Sol: 404
        else subsistema conhecido
            HC->>HC: check() (a mesma checagem do UC04, só para esse subsistema)
            HC->>S: recordStatusCheck(subSystem, "OPERATIONAL" | "DOWN", message?)
            HC--)C: true
            C->>S: getLatestStatus()
            S->>P: subSystem.findMany({ include: { checks: { take: 1 } } })
            P--)S: SubSystem[]
            S--)C: status[]
            C->>C: status.find(item => item.subSystem === subSystem)
            C--)R: res.json(statusDoSubsistema)
            R--)Sol: 200 status atualizado
        end
    end
```

O modelo de dados deste requisito está no [Dicionário de Dados](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Dicion%C3%A1rio-de-Dados).


</details>
