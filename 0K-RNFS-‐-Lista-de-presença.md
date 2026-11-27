```text
Incremento: 1
Escopo: RNF10 a RNF11
Responsável(eis): Miguel Augusto Baptista
Fontes: sistema/api/src/services/listaPresencaService.ts; sistema/api/src/services/permissaoReuniaoService.ts; sistema/api/prisma/schema.prisma
```

# RNF10 — A lista só abre para quem administra a reunião

```text
RNF10 — A lista só abre para quem administra a reunião
Categoria: Externo (legal — privacidade e segurança)
Escopo: GET, PATCH e POST de /api/reunioes/:id/lista-presenca; RF22, RF23 e RF24
Exigência: consultar, marcar e registrar saída ou retorno exigem sessão válida e podeGerirReuniao. Quem pode é o dono da reunião, o administrador da plataforma ou o administrador da comissão
Métrica/critério de aceitação: sem sessão, 401 "Autenticação necessária." Outra pessoa responde 403 "Somente quem administra a reunião pode consultar e alterar a lista de presença." O botão Ver lista de presença não aparece para os demais
Método de verificação: inspeção de listaPresencaService.exigirPermissao, permissaoReuniaoService e ListaPresencaButton. Sem teste executado nesta revisão
Versões/configuração: express 5.2.1; better-auth 1.7.27
Evidência: exigirPermissao chama podeGerirReuniao antes de devolver ou gravar; o botão compara Role.ADMIN, papel ADMINISTRADOR e criadoPorUserId
```

# RNF11 — Uma pessoa, uma marcação

```text
RNF11 — Uma pessoa, uma marcação
Categoria: Produto (confiabilidade)
Escopo: ReuniaoPresenca; updateMark; RF23
Exigência: a mesma pessoa não tem duas marcações manuais na mesma reunião. Sem marcação apaga a linha. A entrada e a saída do registro não são apagadas junto
Métrica/critério de aceitação: a chave primária é (reuniaoId, userId). Presente ou ausente faz upsert. Sem marcação faz deleteMany dessa pessoa
Método de verificação: inspeção de schema.prisma (@@id) e de updateMark. Sem teste contra o MySQL nesta revisão
Versões/configuração: @prisma/client 7.10.0
Evidência: @@id([reuniaoId, userId]); upsert em reuniaoPresenca; deleteMany quando o status é SEM_MARCACAO
```
