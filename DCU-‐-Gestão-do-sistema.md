```text
Incremento: 1
Escopo: RF66 a RF68
Responsável(eis): Bruno Soares Machado
Fontes: sistema/management-better-meet/server/src/controllers/subsystemController.ts; sistema/management-better-meet/server/src/middlewares/authMiddleware.ts; sistema/management-better-meet/server/src/schemas/subsystemSchema.ts; sistema/start-all.ps1; sistema/docker-compose.yml
```

# Atores

| Ator | Responsabilidade |
|---|---|
| Administrador | Controla os subsistemas pelo painel ou aplicativo |
| Administrador do servidor | Faz o setup e o reset no terminal |

## Diagrama

```mermaid
flowchart LR
  A([Administrador]) --- U1([UC63 Controlar subsistema])
  S([Administrador do servidor]) --- U2([UC64 Setup inicial])
  S --- U3([UC65 Resetar o sistema])
```

# UC63 - Iniciar, parar ou reiniciar um subsistema

- **Atores:** Administrador.
- **RF relacionado:** [RF66](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF66).
- **Fluxo principal:** `POST /subsystems/:name/:action`.
- **Fluxos alternativos e erros:** `400`, `401`, `403`, `404` ou `503`.
- **Pós-condições (deste caso):** subsistema no estado pedido.

# UC64 - Preparar e iniciar o sistema

- **Atores:** Administrador do servidor.
- **RF relacionado:** [RF67](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF67).
- **Fluxo principal:** executar `start-all.ps1`.
- **Fluxos alternativos e erros:** falha de dependência interrompe o script.
- **Pós-condições (deste caso):** sistema no ar.

# UC65 - Resetar o sistema

- **Atores:** Administrador do servidor.
- **RF relacionado:** [RF68](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF68).
- **Fluxo principal:** parar, fazer backup opcional e `docker compose down -v`.
- **Fluxos alternativos e erros:** sem `-v`, os dados permanecem.
- **Pós-condições (deste caso):** bancos vazios no reset completo.

