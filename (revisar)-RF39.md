> **Consolidação concluída em 27/11/2026. Documento histórico.**
> Referência vigente: [RF68](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF68). Este endereço foi mantido para preservar links. O rótulo no nome não é mais pendência.
> O texto abaixo é uma versão anterior e não é a especificação atual.

<details>
<summary>Consultar texto histórico - não vigente</summary>

# Reset do sistema

## Descrição 
Este requisito é realizado quando o administrador do servidor deseja encerrar todos os subsistemas e, se desejado, apagar completamente os dados da aplicação e do monitoramento, retornando o sistema ao estado de primeira instalação. O reset é um procedimento operacional executado no servidor: não existe botão nem rota de API que apague os dados. Antes de apagar, os dados podem ser salvos a partir dos volumes definidos no `docker-compose.yml`.

## Entradas
O administrador do servidor deve executar os comandos do PM2 e do Docker no terminal, na pasta `sistema`, e decidir se deseja fazer backup e se deseja apagar os dados. Opcionalmente, pode usar o painel de gestão ou o app mobile para parar os subsistemas.

## Origem 
Este requisito é executado diretamente no terminal do servidor. A etapa de parada também pode ser feita pelo painel de gestão, pelo botão "Parar" de cada subsistema, ou pela tela "Status e reset do sistema" do app.

## Saída  
O PM2 deve listar os processos como parados (`pm2 list`) e o Docker não deve mais listar os volumes removidos (`docker volume ls`). Se feito o backup, devem ser gerados os arquivos `.tar.gz` com o conteúdo de cada volume.

## Destino  
Os processos das APIs são encerrados no PM2 e os containers dos bancos no Docker. No reset completo, os volumes `sistema_db_better_meet_data` (banco da aplicação) e `sistema_db_monitoring_better_meet_data` (banco do monitoramento) são removidos. O backup, quando feito, é gravado na pasta `backup`.

## Ação 
**1. Encerrar os subsistemas.** O administrador deve parar as APIs pelo PM2 (`pm2 stop api monitoring management` ou `pm2 stop all`) e conferir com `pm2 list`. Alternativamente, pelo painel de gestão ou pelo app, deve parar a API de dados, a API de monitoramento e os dois bancos, e por último a própria API de gestão, pois depois dela as ações deixam de funcionar. Em seguida, deve parar os bancos com `docker compose stop`.

**2. Backup (opcional, recomendado).** Com os bancos parados, o administrador deve copiar o conteúdo de cada volume para um arquivo compactado:
```
docker run --rm -v sistema_db_better_meet_data:/data -v ${PWD}/backup:/backup alpine tar czf /backup/db_better_meet_data.tar.gz -C /data .
docker run --rm -v sistema_db_monitoring_better_meet_data:/data -v ${PWD}/backup:/backup alpine tar czf /backup/db_monitoring_better_meet_data.tar.gz -C /data .
```

**3. Apagar os dados (reset completo).** O administrador deve remover os containers e os volumes com `docker compose down -v` e conferir com `docker volume ls`. Remover apenas os containers (`docker compose down`, sem `-v`) **não** apaga os dados, pois eles ficam nos volumes.

**4. Reinicializar.** O administrador deve executar `.\start-all.ps1` ([RF12](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF12)), que recria os containers, os volumes, as tabelas (migrations da API de dados), o administrador padrão e o status inicial dos subsistemas.

**Restauração de um backup.** Com o volume recriado e o container parado:
```
docker run --rm -v sistema_db_better_meet_data:/data -v ${PWD}/backup:/backup alpine sh -c "rm -rf /data/* && tar xzf /backup/db_better_meet_data.tar.gz -C /data"
```
Depois, executar `.\start-all.ps1`. O backup deve ser restaurado na mesma versão do MySQL (`mysql:8.4.0`).

## Pré-condição  
O administrador deve ter acesso ao terminal do servidor, com o PM2 e o Docker instalados. Para usar o painel na etapa de parada, deve estar autenticado como administrador.

## Pós-condição  
Todos os subsistemas devem estar encerrados. No reset completo, os bancos da aplicação e do monitoramento devem estar vazios e, após a reinicialização, o sistema deve estar no estado de primeira instalação, apenas com o administrador padrão. Os arquivos `.env` não são apagados, então segredos e configurações continuam valendo.

## Efeitos colaterais  
Caso a API de gestão seja parada pelo painel antes dos demais, o restante deve ser parado pelo terminal. Caso os volumes sejam removidos sem backup, os usuários, organizações, comissões e todo o histórico de status serão perdidos definitivamente. O prefixo `sistema_` do nome dos volumes vem do nome do projeto do Docker Compose (a pasta do `docker-compose.yml`); se for diferente, o nome real deve ser conferido com `docker volume ls` antes do backup ou da remoção. Para resetar apenas um dos bancos, deve-se remover somente o container e o volume correspondentes.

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

### UC12 — Resetar o sistema

```mermaid
sequenceDiagram
    actor Adm as Administrador do Servidor
    participant Tela as :StatusScreen
    participant MgS as :ManagementService (app)
    participant C as :SubsystemController
    participant PM2 as :PM2Daemon
    participant Docker as :DockerEngine
    participant SA as :StartAllScript

    alt parada pelo terminal
        Adm->>PM2: pm2 stop api monitoring management
        PM2--)Adm: processos parados
    else parada pelo painel ou pelo app (UC08 «extend»)
        loop api, monitoring, os dois bancos e, por último, management (UC09)
            Adm->>Tela: handleAction(entry, "stop")
            Tela->>MgS: runSubsystemAction(token, name, "stop")
            MgS->>C: executeSubsystemAction(req, res) [POST /subsystems/:name/stop]
            alt processo Node (Pm2Service.runSubsystemAction(target, "stop"))
                C->>PM2: pm2.stop(target, done)
                PM2--)C: parado
            else banco (DockerService.runContainerAction(target, "stop"))
                C->>Docker: container.stop()
                Docker--)C: parado
            end
            C--)MgS: 200 / 202
            MgS--)Tela: ok
        end
    end
    Adm->>PM2: pm2 list
    PM2--)Adm: api, monitoring e management stopped
    Adm->>Docker: docker compose stop
    Docker--)Adm: bancos parados
    opt backup antes de apagar
        Adm->>Docker: docker run --rm -v volume:/data -v ./backup:/backup alpine tar czf (cada volume)
        Docker--)Adm: backup/*.tar.gz
    end
    alt reset completo dos dados
        Adm->>Docker: docker compose down -v
        Docker--)Adm: containers e volumes removidos
    else só recriar containers
        Adm->>Docker: docker compose down
        Docker--)Adm: containers removidos (volumes preservados)
    end
    Adm->>SA: .\start-all.ps1
    Note over Adm,SA: ref UC11 — Subir o ambiente completo («include»)
    SA--)Adm: sistema reinicializado
```

Os volumes estão descritos no [Dicionário de Dados](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Dicion%C3%A1rio-de-Dados).


</details>
