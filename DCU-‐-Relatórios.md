```text
Incremento: 1
Escopo: RF63 a RF65
Responsável(eis): Bruno Soares Machado
Fontes: sistema/api/src/routes/organizacaoRoutes.ts; sistema/api/src/routes/comissaoRoutes.ts; sistema/api/src/routes/usuarioRoutes.ts
```

# Atores

| Ator | Responsabilidade |
|---|---|
| Pessoa autenticada | Vê relatórios das organizações e comissões de que participa |
| Administrador | Vê os relatórios globais e o de usuários |

## Diagrama

```mermaid
flowchart LR
  P([Pessoa autenticada]) --- A([UC60 Relatório de organizações])
  P --- B([UC61 Relatório de comissões])
  AD([Administrador]) --- A
  AD --- B
  AD --- C([UC62 Relatório de usuários])
```

# UC60 - Consultar o relatório de organizações

- **Atores:** Pessoa autenticada e Administrador.
- **RF relacionado:** [RF63](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF63).
- **Fluxo principal:** `GET /api/organizacoes/relatorio/minhas` ou `/api/organizacoes/relatorio`.
- **Fluxos alternativos e erros:** sem sessão, `401`; sem permissão na rota global, `403`.
- **Pós-condições (deste caso):** nenhuma gravação.

# UC61 - Consultar o relatório de comissões

- **Atores:** Pessoa autenticada e Administrador.
- **RF relacionado:** [RF64](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF64).
- **Fluxo principal:** `GET /api/comissoes/relatorio/minhas` ou `/api/comissoes/relatorio`.
- **Fluxos alternativos e erros:** sem sessão, `401`; sem permissão na rota global, `403`.
- **Pós-condições (deste caso):** nenhuma gravação.

# UC62 - Consultar o relatório de usuários

- **Atores:** Administrador.
- **RF relacionado:** [RF65](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF65).
- **Fluxo principal:** `GET /api/usuarios/relatorio`.
- **Fluxos alternativos e erros:** sem sessão, `401`; sem permissão na rota global, `403`.
- **Pós-condições (deste caso):** nenhuma gravação.

