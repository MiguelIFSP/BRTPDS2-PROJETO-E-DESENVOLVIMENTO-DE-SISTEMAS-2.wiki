> **Consolidação concluída em 27/11/2026. Documento histórico.**
> Referência vigente: [RF63](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF63), [RF64](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF64), [RF65](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF65) e [RF03](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF03). Este endereço foi mantido para preservar links. O rótulo no nome não é mais pendência.
> O texto abaixo é uma versão anterior e não é a especificação atual.

<details>
<summary>Consultar texto histórico - não vigente</summary>

# Relatórios de usuários, organizações e comissões

## Descrição 
Este requisito é realizado quando o usuário autenticado deseja visualizar indicadores sobre as organizações, as comissões e os usuários do sistema. Os relatórios devem ser calculados pela API de dados a partir das informações atuais do banco. O administrador deve visualizar os relatórios de todas as organizações e comissões e o relatório de usuários da plataforma; o usuário comum deve visualizar apenas os relatórios das organizações e comissões das quais participa. A partir da listagem de usuários, o administrador também pode promover outra pessoa a administradora ou rebaixá-la a usuária comum.

## Entradas
O usuário deve estar autenticado com um token JWT válido e selecionar a aba do relatório desejado: Organizações, Comissões ou Usuários (esta última disponível apenas para administradores). Para alterar um perfil, o administrador escolhe o usuário na listagem e confirma o novo perfil (`ADMIN` ou `USER`).

## Origem 
Este requisito é executado quando o usuário acessa a tela "Relatórios" pela aba **Mais** do aplicativo (Sistema → Relatórios). A listagem de usuários é aberta pelo atalho "Ver todos os usuários". Os relatórios são recarregados sempre que a tela volta a ficar em foco.

## Saída  
Deve ser exibido, para cada relatório:
* **Organizações**: total, quantidade por status (`PENDENTE`, `ACEITA`, `RECUSADA`), crescimento nos últimos 12 meses, distribuição dos papéis dos membros e média de membros por organização (considerando só as organizações aceitas), com o atalho "Ver organizações", que abre a aba Organizações do app com a lista.
* **Comissões**: total, quantidade de organizações envolvidas, comissões por organização, crescimento nos últimos 12 meses, distribuição dos papéis da equipe, média de membros por comissão e o atalho "Ver comissões", que abre a aba Comissões do app com a lista.
* **Usuários**: total, quantidade por papel (`ADMIN`, `USER`), crescimento nos últimos 12 meses, engajamento em organizações e comissões, usuários com papéis de responsabilidade, os 5 usuários mais ativos, tema preferido e o atalho "Ver todos os usuários", que abre a listagem com os vínculos de cada pessoa e a opção de alterar o perfil.

Em caso de falha, o sistema deve informar o motivo apenas na aba afetada. Ao alterar um perfil, o app exibe "Fulano agora é administrador / usuário comum." ou a mensagem de erro da API.

## Destino  
Os relatórios não são armazenados: são calculados a cada requisição a partir das tabelas `User`, `Organizacao`, `OrganizacaoMembro`, `Comissao` e `ComissaoEquipe` e enviados ao aplicativo. A alteração de perfil grava o novo valor em `User.role`.

## Ação 
O sistema deve disponibilizar ao usuário autenticado a tela de relatórios. Ao abri-la, o aplicativo deve requisitar os relatórios conforme o papel do usuário: para o administrador, `GET /api/organizacoes/relatorio`, `GET /api/comissoes/relatorio` e `GET /api/usuarios/relatorio`; para o usuário comum, `GET /api/organizacoes/relatorio/minhas` e `GET /api/comissoes/relatorio/minhas`. A API deve validar o token, ler o papel do usuário no banco a cada requisição e, nas rotas globais, exigir o papel de administrador. Em seguida, deve buscar os registros correspondentes, calcular os indicadores (incluindo os meses sem registros com valor zero, com o mês calculado no fuso de Brasília) e devolver o resultado. Cada relatório deve ser carregado de forma independente. Para alterar um perfil, o app pede confirmação e envia `PATCH /api/usuarios/:id/role` com `{ role }`; a API recusa a alteração do próprio perfil (`403`), recusa rebaixar o único administrador (`409`) e faz a contagem de administradores e a gravação na mesma transação.

## Pré-condição  
O usuário deve estar autenticado no sistema. Para o relatório de usuários e para os relatórios globais, o usuário deve possuir o papel de administrador. Para alterar um perfil, o usuário deve ser administrador e o alvo deve ser outra pessoa.

## Pós-condição  
O usuário deve visualizar os indicadores das organizações, comissões e, se administrador, dos usuários, refletindo os dados atuais do sistema. Após uma alteração de perfil, o novo papel vale na próxima requisição da pessoa à Data API; o app dela só muda as telas no próximo login, e a API de Gestão só reconhece a mudança quando o token vencer (limitação registrada no RNF22).

## Efeitos colaterais  
Caso o token esteja ausente ou inválido, o relatório não deve ser gerado. Caso um usuário comum tente acessar um relatório global ou o relatório de usuários diretamente pela API, o acesso deve ser negado (`403`). Caso um relatório falhe, os demais devem continuar sendo exibidos. Caso o usuário não participe de nenhuma organização ou comissão, o relatório deve ser exibido com os valores zerados. Caso o administrador tente rebaixar o único administrador, a alteração não deve ser realizada (`409`).

## Diagrama de Sequência

> **Notação.** Mesma notação das seções anteriores: linhas de vida `:Classe`, mensagens `método(argumentos)` e respostas com o valor retornado. As classes marcadas com "(app)" ficam no app mobile e as marcadas com "(api)", na Data API. Correspondência entre as classes e o código:
>
> | Classe | Arquivo |
> |---|---|
> | `RelatoriosScreen` | `better-meet/src/app/(tabs)/mais/relatorios/index.tsx` |
> | `RelatorioUsuariosScreen` | `better-meet/src/app/(tabs)/mais/relatorios/usuarios.tsx` |
> | `OrganizacaoService` / `ComissaoService` / `UsuarioService` (app) | `better-meet/src/services/organizacaoService.ts` / `comissaoService.ts` / `usuarioService.ts` |
> | `ApiRouter` | `api/src/routes/organizacaoRoutes.ts`, `comissaoRoutes.ts`, `usuarioRoutes.ts` (montadas em `/api`) |
> | `AuthMiddleware` (api) | `api/src/middlewares/authMiddleware.ts` |
> | `OrganizacaoController` / `ComissaoController` / `UsuarioController` | `api/src/controllers/organizacaoController.ts` / `comissaoController.ts` / `usuarioController.ts` |
> | `OrganizacaoService` / `ComissaoService` / `UsuarioService` (api) | `api/src/services/organizacaoService.ts` / `comissaoService.ts` / `usuarioService.ts` |
> | `MonthlyGrowth` | `api/src/utils/monthlyGrowth.ts` |
> | `PrismaClient` | cliente do Prisma do banco `bettermeet` |

### UC13 — Consultar relatório de organizações

```mermaid
sequenceDiagram
    actor U as Usuário / Administrador
    participant Tela as :RelatoriosScreen
    participant OA as :OrganizacaoService (app)
    participant R as :ApiRouter
    participant Au as :AuthMiddleware
    participant C as :OrganizacaoController
    participant S as :OrganizacaoService (api)
    participant MG as :MonthlyGrowth
    participant P as :PrismaClient

    U->>Tela: abre "Relatórios" pela aba Mais
    Tela->>Tela: useFocusEffect(callback) → loadOrganizacoes()
    alt isAdmin
        Tela->>OA: getReport(token)
        OA->>R: GET /api/organizacoes/relatorio (Bearer token)
    else usuário comum
        Tela->>OA: getReportMine(token)
        OA->>R: GET /api/organizacoes/relatorio/minhas (Bearer token)
    end
    R->>Au: requireAuth(request, response, next)
    Au->>Au: verifyToken(token)
    Au->>P: user.findUnique({ where: { id }, select: { role, email } })
    P--)Au: { role, email } | null
    Au--)R: next() ou AppError(401)
    opt rota global
        R->>Au: requireAdmin(request, response, next)
        Au--)R: next() ou AppError(403)
    end
    alt 401 ou 403
        R--)OA: 401 / 403 { error }
        OA--)Tela: ApiError
        Tela->>Tela: setTabError("organizacoes", errorFeedback(error))
        Tela--)U: erro exibido só na aba Organizações
    else autorizado
        alt rota global
            R->>C: getReport(request, response)
            C->>S: getReport()
            S->>P: organizacao.findMany({ select: reportSelect })
        else rota /minhas
            R->>C: getReportMine(request, response)
            C->>S: getReportMine(userId)
            S->>P: organizacao.findMany({ where: { membros: { some: { userId } } }, select: reportSelect })
        end
        P--)S: Organizacao[]
        S->>S: buildOrganizacaoReport(organizacoes)
        S->>MG: countByMonth(datas de createdAt, 12)
        MG--)S: { mes, quantidade }[] (fuso de Brasília, meses zerados incluídos)
        S--)C: RelatorioOrganizacoes
        C--)R: response.status(200).json(relatorio)
        R--)OA: 200 RelatorioOrganizacoes
        OA--)Tela: OrganizacaoReport
        Tela->>Tela: setOrganizacaoReport(data)
        Tela--)U: indicadores e atalho "Ver organizações"
    end
```

### UC14 — Consultar relatório de comissões

```mermaid
sequenceDiagram
    actor U as Usuário / Administrador
    participant Tela as :RelatoriosScreen
    participant CA as :ComissaoService (app)
    participant R as :ApiRouter
    participant Au as :AuthMiddleware
    participant C as :ComissaoController
    participant S as :ComissaoService (api)
    participant MG as :MonthlyGrowth
    participant P as :PrismaClient

    U->>Tela: seleciona a aba Comissões
    Tela->>Tela: loadComissoes() (já chamado ao abrir a tela)
    alt isAdmin
        Tela->>CA: getReport(token)
        CA->>R: GET /api/comissoes/relatorio (Bearer token)
    else usuário comum
        Tela->>CA: getReportMine(token)
        CA->>R: GET /api/comissoes/relatorio/minhas (Bearer token)
    end
    R->>Au: requireAuth(request, response, next)
    Au--)R: next() ou AppError(401) (role lido do banco, como no UC13)
    opt rota global
        R->>Au: requireAdmin(request, response, next)
        Au--)R: next() ou AppError(403)
    end
    alt 401 ou 403
        R--)CA: 401 / 403 { error }
        CA--)Tela: ApiError
        Tela->>Tela: setTabError("comissoes", errorFeedback(error))
        Tela--)U: erro exibido só na aba Comissões
    else autorizado
        alt rota global
            R->>C: getReport(request, response)
            C->>S: getReport()
            S->>P: comissao.findMany({ select: reportSelect })
        else rota /minhas
            R->>C: getReportMine(request, response)
            C->>S: getReportMine(userId)
            S->>P: comissao.findMany({ where: { equipe: { some: { userId } } }, select: reportSelect })
        end
        P--)S: Comissao[]
        S->>S: buildComissaoReport(comissoes)
        S->>MG: countByMonth(datas de createdAt, 12)
        MG--)S: { mes, quantidade }[]
        S--)C: RelatorioComissoes
        C--)R: response.status(200).json(relatorio)
        R--)CA: 200 RelatorioComissoes
        CA--)Tela: ComissaoReport
        Tela->>Tela: setComissaoReport(data)
        Tela--)U: indicadores e atalho "Ver comissões"
    end
```

### UC15 — Consultar relatório de usuários

```mermaid
sequenceDiagram
    actor Adm as Administrador
    participant Tela as :RelatoriosScreen
    participant TU as :RelatorioUsuariosScreen
    participant UA as :UsuarioService (app)
    participant R as :ApiRouter
    participant Au as :AuthMiddleware
    participant C as :UsuarioController
    participant S as :UsuarioService (api)
    participant P as :PrismaClient

    Adm->>Tela: seleciona a aba Usuários (só existe para ADMIN)
    Tela->>Tela: loadUsuarios() (já chamado ao abrir a tela)
    Tela->>UA: getReport(token)
    UA->>R: GET /api/usuarios/relatorio (Bearer token)
    R->>Au: requireAuth(request, response, next)
    Au--)R: next() ou AppError(401)
    R->>Au: requireAdmin(request, response, next)
    Au--)R: next() ou AppError(403)
    alt 401 ou 403
        R--)UA: 401 / 403 { error }
        UA--)Tela: ApiError
        Tela->>Tela: setTabError("usuarios", errorFeedback(error))
        Tela--)Adm: erro exibido só na aba Usuários
    else autorizado
        R->>C: getReport(request, response)
        C->>S: getReport()
        S->>P: user.findMany({ select: reportSelect, orderBy: { createdAt: "desc" } })
        P--)S: User[] com vínculos
        S->>S: calcula porRole, crescimentoPorMes, engajamento, papéis, maisAtivos, porTema e usuarios
        S--)C: RelatorioUsuarios
        C--)R: response.status(200).json(relatorio)
        R--)UA: 200 RelatorioUsuarios
        UA--)Tela: UsuarioReport
        Tela->>Tela: setUsuarioReport(data)
        Tela--)Adm: indicadores e atalho "Ver todos os usuários"
    end
    opt toca em "Ver todos os usuários"
        Adm->>Tela: toca no atalho
        Tela->>TU: router.push("/mais/relatorios/usuarios")
        TU->>TU: load()
        TU->>UA: getReport(token)
        UA--)TU: UsuarioReport (mesma sequência acima)
        TU->>TU: setUsuarios(report.usuarios)
        TU--)Adm: lista de usuários
        Adm->>TU: toca num usuário
        TU->>TU: openDetails(usuario)
        TU--)Adm: painel com e-mail, perfil, cadastro, organizações e comissões
    end
```

### UC16 — Alterar o perfil de um usuário

```mermaid
sequenceDiagram
    actor Adm as Administrador
    participant TU as :RelatorioUsuariosScreen
    participant UA as :UsuarioService (app)
    participant R as :ApiRouter
    participant Au as :AuthMiddleware
    participant C as :UsuarioController
    participant S as :UsuarioService (api)
    participant P as :PrismaClient

    Adm->>TU: toca em "Tornar administrador" / "Tornar usuário comum"
    TU->>TU: askRoleChange(usuario)
    TU--)Adm: ConfirmDialog com o efeito da mudança
    Adm->>TU: confirma
    TU->>TU: confirmRoleChange()
    TU->>UA: updateRole(token, usuario.id, role)
    UA->>R: PATCH /api/usuarios/:id/role ({ role }, Bearer token)
    R->>Au: requireAuth(request, response, next)
    Au->>P: user.findUnique({ where: { id }, select: { role, email } })
    P--)Au: { role, email } | null
    Au--)R: next() ou AppError(401)
    R->>Au: requireAdmin(request, response, next)
    Au--)R: next() ou AppError(403)
    alt 401 ou 403
        R--)UA: 401 / 403 { error }
    else autorizado
        R->>C: updateRole(request, response)
        C->>C: parseId(request.params.id, "do usuário")
        C->>C: roleSchema.validate(request.body, { stripUnknown: true })
        alt role ausente ou fora de ADMIN/USER
            C--)R: AppError(400)
            R--)UA: 400 { error }
        else role válido
            C->>S: updateRole(actorId, userId, role)
            alt actorId === userId
                S--)C: AppError(403, "Você não pode alterar o seu próprio perfil.")
            else outra pessoa
                S->>P: $transaction(callback)
                P->>P: transaction.user.findUnique({ where: { id: userId }, select: { role } })
                alt usuário não existe
                    P--)S: AppError(404) (rollback)
                else alvo é ADMIN e role é USER
                    P->>P: transaction.user.count({ where: { role: "ADMIN", id: { not: userId } } })
                    alt nenhum outro ADMIN
                        P--)S: AppError(409) (rollback)
                    else há outro ADMIN
                        P->>P: transaction.user.update({ where: { id: userId }, data: { role }, select: userPublicSelect })
                        P--)S: usuário atualizado (commit)
                    end
                else promoção ou role igual
                    P->>P: transaction.user.update({ where: { id: userId }, data: { role }, select: userPublicSelect })
                    P--)S: usuário atualizado (commit)
                end
                S--)C: usuário ou AppError(404 / 409)
            end
            C--)R: response.status(200).json(user) ou erro
            R--)UA: 200 / 403 / 404 / 409
        end
    end
    UA--)TU: { id, role } ou ApiError
    alt sucesso
        TU->>TU: setUsuarios(lista com o novo role) e setFeedback(success)
        TU--)Adm: "<nome> agora é administrador / usuário comum."
    else erro
        TU->>TU: setFeedback(error)
        TU--)Adm: mensagem da API
    end
```

A estrutura das respostas e a alteração de perfil estão descritas no [Dicionário de Dados](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Dicion%C3%A1rio-de-Dados).


</details>
