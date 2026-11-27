```text
Incremento: 1
Escopo: RNF17 a RNF19
Responsável(eis): Cauê Watanabe de Campos
Fontes: sistema/monitoring-better-meet/src/middlewares/authMiddleware.ts; sistema/monitoring-better-meet/src/middlewares/apiKeyMiddleware.ts; sistema/monitoring-better-meet/src/jobs/healthCheckJob.ts; sistema/monitoring-better-meet/src/utils/timeZone.ts; sistema/monitoring-better-meet/src/app.ts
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
