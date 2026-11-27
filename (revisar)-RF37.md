> **Consolidação concluída em 27/11/2026. Documento histórico.**
> Referência vigente: [RF66](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF66). Este endereço foi mantido para preservar links. O rótulo no nome não é mais pendência.
> O texto abaixo é uma versão anterior e não é a especificação atual.

<details>
<summary>Consultar texto histórico - não vigente</summary>

# Reinicialização de subsistemas

## Descrição 
Este requisito é realizado quando o administrador deseja iniciar, parar ou reiniciar um subsistema do Better Meet sem precisar acessar diretamente o servidor. O painel de gestão e a tela "Status e reset do sistema" do app mobile (para administradores) devem permitir essas ações sobre a API de dados, a API de monitoramento, os dois bancos de dados e a própria API de gestão, refletindo o novo status após a ação.

## Entradas
O administrador deve informar usuário ou e-mail e senha na tela de login do painel (no app, vale o login normal do aplicativo). Depois de autenticado, deve selecionar o subsistema (`api`, `monitoring`, `management`, `database` ou `monitoring-database`) e a ação desejada (`start`, `stop` ou `restart`).

## Origem 
Este requisito é executado quando o administrador acessa o painel de gestão (`/admin`) ou a tela "Status e reset do sistema" do app (aba **Mais**) e clica em "Iniciar", "Parar" ou "Reiniciar" no card de um subsistema.

## Saída  
Deve ser exibido o card do subsistema com o status atualizado e o histórico dos últimos 30 dias. Em caso de falha, o sistema deve informar o motivo (sessão expirada, acesso restrito a administradores, subsistema desconhecido ou erro ao executar a ação).

## Destino  
A ação é executada no gerenciador de processos PM2 (para `api`, `monitoring` e `management`) ou no Docker Engine (para os containers `mysql_better_meet_dev` e `mysql_monitoring_better_meet_dev`). O novo status do subsistema é registrado no banco de monitoramento. A API de gestão não possui banco de dados próprio.

## Ação 
O sistema deve autenticar o administrador pela API de dados e liberar o painel apenas se o papel for `ADMIN` (o painel usa `POST /login`, mantido sem o prefixo `/api` como exceção temporária; no app, os botões só aparecem para `ADMIN`). Ao receber uma ação, a API de gestão deve validar o token e o papel, consultar a lista fixa de subsistemas permitidos e executar a ação pelo PM2 ou pelo Docker, conforme o tipo do subsistema. Quando a ação for sobre a própria API de gestão, o sistema deve responder antes (`202`) e só então executar o comando, pois o processo será encerrado. Após a ação, o painel ou o app deve aguardar 5 segundos, solicitar à API de monitoramento a checagem imediata daquele subsistema, aguardar mais 5 segundos e atualizar o status na tela. A API de gestão deve registrar o próprio status na monitoração ao iniciar (`OPERATIONAL`) e ao parar (`MAINTENANCE`). No app, se a API de gestão não estiver `OPERATIONAL`, todos os botões ficam desabilitados com o aviso para religá-la no servidor; se a monitoring ou o banco dela não estiverem operacionais, o app avisa que o status pode estar desatualizado.

## Pré-condição  
O administrador deve possuir uma conta com papel `ADMIN` e estar autenticado no painel. A API de gestão deve estar em execução.

## Pós-condição  
O subsistema deve estar no estado solicitado e o painel deve refletir o status atualizado.

## Efeitos colaterais  
Caso o token esteja ausente ou inválido, ou o usuário não seja administrador, a ação não deve ser executada. Caso a ação ou o subsistema não pertençam aos valores permitidos, nenhum comando deve ser enviado ao PM2 ou ao Docker. Caso a execução falhe, o erro deve ser exibido e reportado à monitoração, mantendo os botões disponíveis para nova tentativa. Enquanto a própria API de gestão estiver parada, nenhuma ação funciona pelo painel nem pelo app, e ela só pode ser religada pelo terminal do servidor (`pm2 start management`). O card do aplicativo mobile apenas exibe status, pois o aplicativo não é um processo do servidor. A API de gestão lê o papel do próprio token: um administrador rebaixado continua podendo agir até o token vencer (7 dias) ou até entrar de novo.

## Diagrama de Sequência

> **Notação.** Mesma notação da seção de Status: linhas de vida `:Classe`, mensagens `método(argumentos)` e respostas com o valor retornado. PM2, Docker Engine e o script de setup são sistemas externos; as mensagens enviadas a eles são os comandos ou funções que o código chama. Correspondência entre as classes e o código:
>
> | Classe | Arquivo |
> |---|---|
> | `AdminLoginScreen` | `management-better-meet/web/src/app/login.tsx` |
> | `StatusScreen` / `ManagementService` (app) / `MonitoringService` (app) | `better-meet/src/app/(tabs)/mais/status.tsx` / `better-meet/src/services/managementService.ts` / `monitoringService.ts` |
> | `SubsystemRouter` | `management-better-meet/server/src/routes/subsystem.routes.ts` |
> | `AuthMiddleware` (gestão) | `management-better-meet/server/src/middlewares/auth.ts` |
> | `SubsystemController` | `management-better-meet/server/src/controllers/subsystem.controller.ts` |
> | `Pm2Service` / `DockerService` | `management-better-meet/server/src/services/pm2.service.ts` / `docker.service.ts` |
> | `ManagementServer` | `management-better-meet/server/src/server.ts` |
> | `MonitoringReporter` | `management-better-meet/server/src/services/monitoringReporter.ts` |
> | `AuthController` / `AuthService` | `api/src/controllers/authController.ts` / `api/src/services/authService.ts` |
> | `UsuarioService` (api) | `api/src/services/usuarioService.ts` |
> | `StartAllScript` | `sistema/start-all.ps1` (funções PowerShell) |
>
> O painel web segue as mesmas sequências do app no UC08 e no UC09, com a `DashboardScreen.handleAction(name, action)` e o seu `managementService.runSubsystemAction(name, action, token)`.

### UC07 — Autenticar administrador

```mermaid
sequenceDiagram
    actor Adm as Administrador
    participant L as :AdminLoginScreen
    participant AC as :AuthController
    participant AS as :AuthService
    participant Store as :AuthStore
    participant MR as :MonitoringService (web)

    Adm->>L: informa usuário/e-mail e senha
    Adm->>L: handleLogin()
    L->>L: validateForm()
    L->>AC: POST /login ({ identifier, password })
    alt falha de rede
        AC--)L: erro de conexão
        L->>MR: reportManagementError(message, stack, { context: "LoginScreen.handleLogin", isBlocking: true })
        L--)Adm: "falha de conexão"
    else Data API respondeu
        AC->>AS: login(identifier, password)
        alt credenciais inválidas
            AS--)AC: AppError(401)
            AC--)L: 401 { error }
            L--)Adm: "usuário/senha inválidos"
        else credenciais válidas
            AS--)AC: { id, name, email, role, token }
            AC--)L: 200 { id, name, email, role, token }
            alt role !== "ADMIN"
                L--)Adm: "Este painel é restrito a administradores"
            else role === "ADMIN"
                L->>Store: login({ id, name, email, role }, token)
                Store--)L: sessão salva (AsyncStorage)
                L--)Adm: abre o painel
            end
        end
    end
```

### UC08 — Iniciar, parar ou reiniciar um subsistema

```mermaid
sequenceDiagram
    actor Adm as Administrador
    participant Tela as :StatusScreen
    participant MgS as :ManagementService (app)
    participant R as :SubsystemRouter
    participant Au as :AuthMiddleware
    participant C as :SubsystemController
    participant P2 as :Pm2Service
    participant D as :DockerService
    participant MS as :MonitoringService (app)

    Adm->>Tela: toca em Iniciar / Parar / Reiniciar
    Tela->>Tela: handleAction(entry, action)
    Tela->>MgS: runSubsystemAction(token, name, action)
    MgS->>R: POST /subsystems/:name/:action (Bearer token)
    R->>Au: requireAuth(request, response, next)
    Au--)R: next() ou 401
    R->>Au: requireAdmin(request, response, next)
    Au--)R: next() ou 403
    alt 401 ou 403
        R--)MgS: 401 / 403 { error }
        MgS--)Tela: ApiError
        Tela--)Adm: exibe o erro (401 volta ao login)
    else autorizado
        R->>C: executeSubsystemAction(req, res)
        alt action fora de VALID_ACTIONS
            C--)R: res.status(400).json({ error })
            R--)MgS: 400
        else name fora de SUBSYSTEMS
            C--)R: res.status(404).json({ error })
            R--)MgS: 404
        else name e action válidos
            alt kind === "pm2"
                C->>P2: runSubsystemAction(target, action)
                P2->>P2: connectPm2()
                P2->>P2: pm2.start(target, done) / pm2.stop(target, done) / pm2.restart(target, done)
                P2--)C: void ou Error
            else kind === "docker"
                C->>D: runContainerAction(target, action)
                D->>D: docker.getContainer(target).start() / stop() / restart()
                D--)C: void ou Error
            end
            alt falha ao executar
                C--)R: res.status(500).json({ error })
                R--)MgS: 500
                MgS--)Tela: ApiError(500)
                Tela->>MS: reportRequestFailure(error, "StatusScreen.handleAction", false)
                Tela--)Adm: exibe o erro e mantém os botões
            else sucesso
                C--)R: res.status(200).json({ subsystem, action, status: "ok" })
                R--)MgS: 200
                MgS--)Tela: ok
                Tela->>Tela: wait(5000)
                Tela->>MS: checkSubSystemNow(monitoringKey)
                MS--)Tela: SubSystemStatus (ver UC06)
                Tela->>Tela: wait(5000)
                Tela->>Tela: loadStatus() (ver UC01 e UC03)
                Tela--)Adm: card atualizado
            end
        end
    end
```

### UC09 — Reiniciar a própria API de Gestão

```mermaid
sequenceDiagram
    actor Adm as Administrador
    participant Tela as :StatusScreen
    participant MgS as :ManagementService (app)
    participant C as :SubsystemController
    participant P2 as :Pm2Service
    participant PM2 as :PM2Daemon
    participant Srv as :ManagementServer
    participant Rep as :MonitoringReporter
    participant Nova as :ManagementServer (nova instância)

    Adm->>Tela: toca em Parar / Reiniciar no card da API de Gestão
    Tela->>MgS: runSubsystemAction(token, "management", action)
    MgS->>C: executeSubsystemAction(req, res) [POST /subsystems/management/:action]
    Note over MgS,C: SubsystemRouter, requireAuth e requireAdmin como no UC08
    C->>C: name === SELF_NAME
    C--)MgS: res.status(202).json({ subsystem, action, status: "accepted" })
    MgS--)Tela: ok
    C->>C: setTimeout(callback, 100)
    C->>P2: runSubsystemAction("management", action)
    P2->>PM2: pm2.stop("management", done) / pm2.restart("management", done)
    PM2-)Srv: SIGTERM
    Srv->>Srv: shutdown()
    Srv->>Rep: reportStatus("MAINTENANCE", "Parada solicitada")
    Rep--)Srv: void (falha de rede é silenciada)
    Srv->>Srv: server.close()
    Srv->>Srv: process.exit(0)
    opt action === "restart"
        PM2-)Nova: inicia uma nova instância
        Nova->>Nova: app.listen(PORT, callback)
        Nova->>Rep: reportStatus("OPERATIONAL", "Serviço iniciado")
    end
    Tela->>Tela: wait(5000), checkSubSystemNow("management"), wait(5000), loadStatus()
    Tela--)Adm: card atualizado (ações desabilitadas se a API de Gestão não voltou)
```

### UC10 — Reportar o próprio status

```mermaid
sequenceDiagram
    participant PM2 as :PM2Daemon
    participant Srv as :ManagementServer
    participant Rep as :MonitoringReporter
    participant Mon as :StatusRouter (monitoring)

    alt ao iniciar
        PM2-)Srv: inicia o processo
        Srv->>Srv: app.listen(PORT, callback)
        Srv->>Rep: reportStatus("OPERATIONAL", "Serviço iniciado")
    else ao parar
        PM2-)Srv: SIGINT / SIGTERM
        Srv->>Srv: shutdown()
        Srv->>Rep: reportStatus("MAINTENANCE", "Parada solicitada")
    end
    Rep->>Rep: setTimeout(controller.abort, REPORT_TIMEOUT_MS)
    Rep->>Mon: POST /monitoring-better-meet/status (x-api-key, { subSystem: "management", status, message })
    Mon--)Rep: 201 StatusCheck (ver UC05) ou erro
    Rep->>Rep: clearTimeout(timeout) (erro só vai para o log)
    Rep--)Srv: void
    opt ao parar
        Srv->>Srv: server.close()
        Srv->>Srv: process.exit(0)
    end
```

O modelo de dados deste requisito está no [Dicionário de Dados](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Dicion%C3%A1rio-de-Dados).


</details>
