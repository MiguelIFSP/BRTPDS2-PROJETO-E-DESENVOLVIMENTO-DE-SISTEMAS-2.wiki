```text
Incremento: 1
Escopo: RF66 a RF68
Responsável(eis): Bruno Soares Machado
Fontes: sistema/management-better-meet/server/src/controllers/subsystemController.ts; sistema/management-better-meet/server/src/middlewares/authMiddleware.ts; sistema/management-better-meet/server/src/schemas/subsystemSchema.ts; sistema/start-all.ps1
```

# Controlar um subsistema (UC63)

```mermaid
sequenceDiagram
  participant C as Painel ou aplicativo
  participant G as API de Gestão
  participant D as API de Dados
  participant E as PM2 ou Docker
  C->>G: POST /subsystems/:name/:action
  G->>D: GET /api/usuarios/me
  D-->>G: perfil atual
  alt a própria API de gestão
    G-->>C: 202
    G->>E: executa a ação
  else outro subsistema
    G->>E: executa a ação
    G-->>C: 200
  end
```

# Setup inicial (UC64)

```mermaid
sequenceDiagram
  actor S as Administrador do servidor
  participant P as start-all.ps1
  participant K as Docker
  participant M as Prisma
  participant E as PM2
  S->>P: executa o script
  P->>P: npm install e arquivos .env
  P->>K: docker compose up -d
  P->>M: prisma migrate deploy
  P->>E: pm2 start ecosystem.config.js
  P->>P: status inicial, checagens e painel
  P-->>S: endereço do painel
```

# Reset do sistema (UC65)

```mermaid
sequenceDiagram
  actor S as Administrador do servidor
  participant E as PM2
  participant K as Docker
  S->>E: pm2 stop
  S->>K: docker compose stop
  opt backup
    S->>K: copia os volumes
  end
  opt reset completo
    S->>K: docker compose down -v
  end
```

