```text
Incremento: 1
Escopo: RNF15 a RNF16
Responsável(eis): Cauê Watanabe de Campos
Fontes: sistema/api/src/services/reuniaoService.ts; sistema/api/src/services/permissaoReuniaoService.ts; sistema/api/prisma/schema.prisma
```

# RNF15 — A reunião nasce numa comissão aceita e só quem gere a altera

```text
RNF15 — A reunião nasce numa comissão aceita e só quem gere a altera
Categoria: Externo (legal — privacidade e segurança)
Escopo: POST /api/reunioes; PATCH e DELETE /api/reunioes/:id; POST /api/reunioes/:id/convites; RF29, RF30, RF31 e RF32
Exigência: criar exige sessão, ser membro da equipe e a organização da comissão estar ACEITA. O papel de administrador da plataforma não dispensa a equipe. Editar, excluir e convidar exigem podeGerirReuniao: dono, administrador da plataforma ou administrador da comissão
Métrica/critério de aceitação: sem sessão, 401 "Autenticação necessária." Fora da equipe, 403 "Você não é membro desta comissão." Organização não aceita, 409 "A organização da comissão ainda não foi aprovada." Sem poder de gestão, 403 "Você não pode editar esta reunião.", "Você não pode remover esta reunião." ou "Você não pode convidar membros para esta reunião."
Método de verificação: inspeção de assertMembroDaComissao e podeGerirReuniao. Sem teste executado nesta revisão
Versões/configuração: express 5.2.1; better-auth 1.7.27
Evidência: create chama assertMembroDaComissao; update, delete e inviteMembers chamam podeGerirReuniao
```

# RNF16 — Uma pessoa, um convite

```text
RNF16 — Uma pessoa, um convite
Categoria: Produto (confiabilidade)
Escopo: ConviteReuniao; RF29 e RF32
Exigência: a mesma pessoa não tem dois convites na mesma reunião. O criador não é convidado. Só entra membro da comissão. Quem já tem convite é ignorado no novo envio
Métrica/critério de aceitação: a chave única é (reuniaoId, userId). O criador na lista responde 400 "O criador não precisa receber convite." Na criação, convidado de fora responde 400 "Todos os convidados precisam participar da comissão." No convite posterior, criador ou pessoa de fora responde 400 "Convide apenas membros da comissão, sem incluir o criador."
Método de verificação: inspeção de schema.prisma, create e inviteMembers. Sem teste contra o MySQL nesta revisão
Versões/configuração: @prisma/client 7.10.0
Evidência: @@unique([reuniaoId, userId]); createMany usa skipDuplicates; o convite já existente não entra em novos
```
