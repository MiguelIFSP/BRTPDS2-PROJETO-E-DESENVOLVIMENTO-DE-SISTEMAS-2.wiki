```text
Incremento: 1
Escopo: RF38 a RF43
Responsável(eis): Bruno Soares Machado
Fontes: sistema/monitoring-better-meet/src/routes/statusRoutes.ts; sistema/monitoring-better-meet/src/jobs/healthCheckJob.ts
```

# Atores

| Ator | Responsabilidade |
|---|---|
| Pessoa autenticada | Consulta status, relatório diário e histórico |
| Agendador | Executa a checagem a cada 3 horas |
| Cliente ou servidor | Registra status e pede checagem imediata |

## Diagrama

```mermaid
flowchart LR
  P([Pessoa autenticada]) --- A([UC54 Consultar status atual])
  P --- B([UC55 Consultar relatório diário])
  P --- C([UC56 Consultar histórico])
  G([Agendador]) --- D([UC57 Checagem periódica])
  S([Cliente ou servidor]) --- E([UC58 Registrar status])
  S --- F([UC59 Checagem imediata])
```

# UC54 - Consultar o status atual

- **Atores:** Pessoa autenticada.
- **RF relacionado:** [RF38](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF38).
- **Fluxo principal:** `GET /api/status`.
- **Fluxos alternativos e erros:** sem sessão, `401`.
- **Pós-condições (deste caso):** nenhuma gravação.

# UC55 - Consultar o relatório diário

- **Atores:** Pessoa autenticada.
- **RF relacionado:** [RF39](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF39).
- **Fluxo principal:** `GET /api/status/daily`.
- **Fluxos alternativos e erros:** data inválida, `400`; sem sessão, `401`.
- **Pós-condições (deste caso):** nenhuma gravação.

# UC56 - Consultar o histórico de um subsistema

- **Atores:** Pessoa autenticada.
- **RF relacionado:** [RF40](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF40-Consultar-o-historico-de-um-subsistema).
- **Fluxo principal:** `GET /api/status/:subSystemId/history`.
- **Fluxos alternativos e erros:** id ou período inválido e subsistema inexistente são recusados.
- **Pós-condições (deste caso):** nenhuma gravação.

# UC57 - Executar a checagem periódica

- **Atores:** Agendador.
- **RF relacionado:** [RF41](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF41).
- **Fluxo principal:** em `0 */3 * * *`, as seis checagens rodam em paralelo.
- **Fluxos alternativos e erros:** falha grava `DOWN`; o aplicativo não recebe `OPERATIONAL` se houver erro recente.
- **Pós-condições (deste caso):** novos registros em `StatusCheck`.

# UC58 - Registrar status

- **Atores:** Servidor, aplicativo ou painel.
- **RF relacionado:** [RF42](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF42).
- **Fluxo principal:** `POST /api/status` (chave interna) ou `POST /api/status/report` (sessão).
- **Fluxos alternativos e erros:** credencial ou dado inválido é recusado.
- **Pós-condições (deste caso):** novo registro em `StatusCheck`.

# UC59 - Disparar a checagem imediata

- **Atores:** Administrador, painel ou script.
- **RF relacionado:** [RF43](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF43).
- **Fluxo principal:** `POST /api/status/:subSystem/check`.
- **Fluxos alternativos e erros:** subsistema desconhecido, `404`.
- **Pós-condições (deste caso):** status atualizado.

