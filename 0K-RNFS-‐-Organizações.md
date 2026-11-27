```text
Incremento: 1
Escopo: RNF06 a RNF07
Responsável(eis): Cauê Watanabe de Campos
Fontes: sistema/api/src/routes/organizacaoRoutes.ts; sistema/api/src/middlewares/authMiddleware.ts; sistema/api/src/services/organizacaoService.ts; sistema/api/prisma/schema.prisma
```

# RNF06 — Acesso às organizações só com sessão e papel conferido

```text
RNF06 — Acesso às organizações só com sessão e papel conferido
Categoria: Externo (legal — privacidade e segurança)
Escopo: criar, listar, abrir, renomear, analisar, excluir a organização e responder pedido de acesso; RF08 a RF16
Exigência: nenhuma dessas rotas executa consulta ou gravação sem sessão válida, e o papel da plataforma é lido no banco a cada requisição. Listar todas e mudar o status exigem Role.ADMIN. Renomear exige Role.ADMIN, CRIADOR ou GERENTE. Excluir exige Role.ADMIN ou CRIADOR. Abrir a organização exige ser membro ou Role.ADMIN. Analisar o pedido de acesso exige CRIADOR ou GERENTE naquela organização, mesmo que a pessoa seja administradora da plataforma
Métrica/critério de aceitação: rota sem Authorization e sem cookie responde 401 "Autenticação necessária."; sessão inválida ou conta ausente responde 401 "Sessão inválida. Entre novamente."; GET /api/organizacoes e PATCH /api/organizacoes/:id/status sem Role.ADMIN respondem 403 "Acesso restrito ao administrador."; renomear sem permissão responde 403 "Somente o criador ou o gerente pode editar a organização."; excluir sem permissão responde 403 "Somente o criador pode excluir a organização."; abrir sem ser membro e sem Role.ADMIN responde 403 "Você não é membro desta organização."; analisar pedido sem o papel responde 403 "Somente o criador ou o gerente pode analisar pedidos de acesso."
Método de verificação: inspeção de organizacaoRoutes.ts, authMiddleware.ts e organizacaoService.ts. Sem teste executado nesta revisão
Versões/configuração: express 5.2.1; better-auth 1.7.27; @prisma/client 7.10.0
Evidência: cada rota de organização deste bloco declara requireAuth; getAll e updateStatus declaram requireAdmin; requireAuth faz user.findUnique do role; assertCanManage libera Role.ADMIN, CRIADOR e GERENTE no renomear; assertPodeAnalisarPedido não trata Role.ADMIN
```

# RNF07 — Uma pessoa, um pedido

```text
RNF07 — Uma pessoa, um pedido
Categoria: Produto (confiabilidade)
Escopo: PedidoAcessoOrganizacao; solicitarAcesso; RF15
Exigência: a mesma pessoa não tem dois pedidos na mesma organização
Métrica/critério de aceitação: a chave única é (organizacaoId, userId). Pedido já PENDENTE responde 409 "Você já solicitou acesso a esta organização." A violação da chave única vira a mesma mensagem
Método de verificação: inspeção de schema.prisma (@@unique) e de solicitarAcesso. Sem teste contra o MySQL nesta revisão
Versões/configuração: as mesmas do RNF06
Evidência: @@unique([organizacaoId, userId]); catch de UNIQUE_VIOLATION em solicitarAcesso
```
