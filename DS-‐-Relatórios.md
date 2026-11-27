```text
Incremento: 1
Escopo: RF63 a RF65
Responsável(eis): Bruno Soares Machado
Fontes: sistema/api/src/routes/organizacaoRoutes.ts; sistema/api/src/routes/comissaoRoutes.ts; sistema/api/src/routes/usuarioRoutes.ts
```

# Consultar um relatório (UC60 a UC62)

```mermaid
sequenceDiagram
  participant T as Tela Relatórios
  participant A as API de Dados
  T->>A: GET relatório do assunto
  A->>A: requireAuth e, na rota global, requireAdmin
  alt sem permissão
    A-->>T: 401 ou 403
  else autorizado
    A-->>T: 200 indicadores calculados
  end
```

