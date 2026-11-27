```text
Incremento: 1
Escopo: RF38 a RF43
Responsável(eis): Bruno Soares Machado
Fontes: sistema/monitoring-better-meet/src/routes/statusRoutes.ts; sistema/monitoring-better-meet/src/controllers/statusController.ts; sistema/monitoring-better-meet/src/jobs/healthCheckJob.ts
```

# Consultar status, relatório diário e histórico (UC54 a UC56)

```mermaid
sequenceDiagram
  participant C as Aplicativo ou painel
  participant M as statusController
  participant S as statusCheckService
  C->>M: GET /api/status
  M->>S: getLatest()
  S-->>M: status atual
  M-->>C: 200
  C->>M: GET /api/status/:subSystemId/history?days=30
  M->>S: getHistory(subSystemId, days)
  S-->>M: histórico
  M-->>C: 200
  Note over C,M: GET /api/status/daily chama getDaily(date). As telas não usam essa rota.
```

# Checagem periódica (UC57)

```mermaid
sequenceDiagram
  participant J as healthCheckJob
  participant X as Subsistemas
  participant S as statusCheckService
  J->>X: seis checagens em paralelo
  X-->>J: resposta ou falha
  J->>S: record(nome, status)
  Note over J,S: mobile-app só recebe OPERATIONAL sem erro nas últimas 6 horas
```

# Registrar status (UC58)

```mermaid
sequenceDiagram
  participant C as Cliente ou servidor
  participant M as statusController
  participant S as statusCheckService
  alt chave interna
    C->>M: POST /api/status
    M->>S: record(...)
  else sessão
    C->>M: POST /api/status/report
    M->>S: report(user, data)
  end
  M-->>C: 201
```

# Checagem imediata (UC59)

```mermaid
sequenceDiagram
  participant C as Cliente ou script
  participant M as statusController
  participant J as healthCheckJob
  participant S as statusCheckService
  C->>M: POST /api/status/:subSystem/check
  M->>J: runSingle(subSystem)
  alt desconhecido
    J-->>M: false
    M-->>C: 404
  else conhecido
    J->>S: record(...)
    J-->>M: true
    M->>S: getLatest()
    M-->>C: 200
  end
```

