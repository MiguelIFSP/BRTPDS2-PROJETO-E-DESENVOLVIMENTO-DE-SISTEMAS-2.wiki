> **Consolidação concluída em 27/11/2026. Documento histórico.**
> Referência vigente: [RF67](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF67). Este endereço foi mantido para preservar links. O rótulo no nome não é mais pendência.
> O texto abaixo é uma versão anterior e não é a especificação atual.

<details>
<summary>Consultar texto histórico - não vigente</summary>

# Setup inicial e inicialização do sistema

## Descrição 
Este requisito é realizado quando o administrador do servidor deseja preparar e iniciar todos os subsistemas do Better Meet de uma só vez, numa máquina nova, depois de uma parada total ou depois de um reset do sistema. O sistema deve fornecer um único script (`sistema/start-all.ps1`) que instala as dependências, configura os arquivos de ambiente, sobe os bancos de dados e as APIs e prepara o painel de gestão.

## Entradas
O administrador do servidor deve executar o script `.\start-all.ps1` na pasta `sistema`. Não há campos a informar: os segredos são gerados automaticamente e o IP da máquina na rede é detectado pelo script.

## Origem 
Este requisito é executado diretamente no terminal do servidor, fora do painel de gestão.

## Saída  
Devem ser exibidas no terminal as etapas executadas e, ao final, o endereço do painel de gestão (`http://<IP>:3335/admin`). Em caso de falha, o script deve informar a etapa e o motivo.

## Destino  
Os arquivos `.env` de cada projeto são criados ou corrigidos; os containers e volumes dos bancos são criados no Docker; as tabelas são criadas pelas migrations (API de dados) ou sincronizadas pelo Prisma (monitoramento); as APIs passam a ser executadas pelo PM2; o administrador padrão é gravado no banco da aplicação; e o status inicial dos subsistemas é gravado no banco de monitoramento.

## Ação 
O script deve verificar se o PM2 está instalado e instalá-lo se necessário; executar `npm install` em todos os projetos, conferindo se o Prisma instalado está na versão 7.10.0; criar cada `.env` a partir do `.env.example` ou corrigir o existente, gerando uma única chave JWT e uma única chave de API interna reaproveitadas em todos os projetos e trocando `localhost` pelo IP da máquina (inclusive nas três URLs do app: dados, monitoramento e gestão); subir os bancos com `docker compose up -d` e aguardar que respondam; aplicar as migrations versionadas da API de dados (`prisma migrate deploy`, registrando a baseline uma única vez se o banco tiver sido criado por `db push`) e, na API de monitoramento, sincronizar o schema apenas se houver divergência; compilar a API de monitoramento e a API de gestão; iniciar as três APIs com `pm2 start ecosystem.config.js`; registrar um status inicial `UNKNOWN` para cada subsistema sem registro e disparar a checagem real de cada um; e, por fim, gerar o painel de gestão, servido pela API de gestão em `/admin`. Ao iniciar, a API de dados deve garantir a existência do administrador padrão definido em `ADMIN_EMAIL` / `ADMIN_PASSWORD` no `api/.env` (no `.env.example`: `admin@bettermeet.com` / `Admin123!`), e o script faz login com essas credenciais em `POST /api/login`.

## Pré-condição  
O Node.js e o Docker Desktop devem estar instalados e em execução na máquina. O administrador deve ter acesso ao terminal do servidor.

## Pós-condição  
Os bancos de dados, a API de dados, a API de monitoramento e a API de gestão devem estar em execução, com o status inicial registrado, e o painel de gestão deve estar acessível.

## Efeitos colaterais  
Caso o PM2 não possa ser instalado, o `npm install` falhe ou a versão do Prisma esteja diferente da esperada, o script deve ser interrompido informando o projeto afetado. Caso o IP da rede não seja detectado, deve ser usado `localhost`, com o aviso de que o aplicativo em um celular físico não conseguirá se conectar. Caso as APIs não respondam a tempo, o registro do status inicial deve ser ignorado sem interromper o script. Caso as migrations falhem, o script avisa e continua. Caso `ADMIN_EMAIL`/`ADMIN_PASSWORD` não estejam definidos, o administrador padrão não é criado e o registro do status inicial é ignorado. O script pode ser executado novamente sem duplicar containers e sem sobrescrever segredos já válidos.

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

### UC11 — Subir o ambiente completo

```mermaid
sequenceDiagram
    actor Adm as Administrador do Servidor
    participant SA as :StartAllScript
    participant Docker as :DockerEngine
    participant PM2 as :PM2Daemon
    participant Api as :DataApiServer
    participant US as :UsuarioService (api)
    participant Mon as :StatusRouter (monitoring)

    Adm->>SA: .\start-all.ps1
    SA->>SA: npm install -g pm2 (se faltar) e npm install em cada projeto
    SA->>SA: Find-SharedSecret(Projects, Keys = JWT_SECRET)
    SA->>SA: Find-SharedSecret(Projects, Keys = INTERNAL_API_KEY, EXPO_PUBLIC_MONITORING_API_KEY)
    SA->>SA: Get-LocalIPv4()
    loop cada projeto
        SA->>SA: Sync-EnvFile(ProjectPath, SharedValues, LocalIp, IpDetected)
    end
    SA->>Docker: docker compose up -d
    Docker--)SA: containers em execução
    SA->>SA: Wait-ForMySQL(ContainerName = "mysql_better_meet_dev")
    SA->>SA: Wait-ForMySQL(ContainerName = "mysql_monitoring_better_meet_dev")
    SA->>SA: Deploy-PrismaMigrations(ProjectPath = api, ProjectName = "api", BaselineMigrations)
    SA->>SA: Sync-PrismaSchema(ProjectPath = monitoring-better-meet, ProjectName)
    SA->>SA: npm run build (monitoring-better-meet, management/server)
    SA->>PM2: pm2 start ecosystem.config.js
    PM2-)Api: inicia api (e monitoring, management)
    PM2--)SA: processos iniciados
    Api->>US: ensureDefaultAdmin()
    US--)Api: administrador ADMIN_EMAIL garantido
    SA->>SA: Wait-ForHttp(Url = "http://localhost:3333/health")
    SA->>SA: Wait-ForHttp(Url = "http://localhost:3334/health")
    SA->>SA: Read-EnvValues(Path = "api/.env")
    SA->>Api: POST /api/login ({ identifier: ADMIN_EMAIL, password: ADMIN_PASSWORD })
    Api--)SA: { token }
    SA->>Mon: GET /monitoring-better-meet/status (Bearer token)
    Mon--)SA: status[] atual
    loop cada subsistema sem registro
        SA->>Mon: POST /monitoring-better-meet/status (x-api-key, { subSystem, status: "UNKNOWN", message })
        Mon--)SA: 201 StatusCheck
    end
    loop os 6 subsistemas
        SA->>Mon: POST /monitoring-better-meet/status/:subSystem/check (x-api-key)
        Mon--)SA: status checado (ver UC06)
    end
    SA->>SA: npm run export:web (painel servido em /admin)
    SA--)Adm: "Painel em http://IP:3335/admin"
```




</details>
