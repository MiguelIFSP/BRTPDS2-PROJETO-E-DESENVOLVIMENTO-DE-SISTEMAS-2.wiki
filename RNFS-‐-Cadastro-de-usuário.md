```text
Incremento: 1
Escopo: RNF01 a RNF03
Responsável(eis): Breno Nobre de Souza
Fontes: sistema/api/src/lib/auth.ts; sistema/api/src/services/organizacaoService.ts; sistema/api/prisma/schema.prisma
```

# RNF01 — No máximo cinco logins por minuto

```text
RNF01 — No máximo cinco logins por minuto
Categoria: Externo (legal — privacidade e segurança)
Escopo: POST /api/auth/sign-in/email; RF02
Exigência: a entrada por e-mail e senha aceita no máximo cinco tentativas na janela de 60 segundos. O administrador não libera nem bloqueia o login de outra pessoa
Métrica/critério de aceitação: a sexta tentativa nessa janela responde 429. O app mostra "Muitas tentativas. Aguarde alguns minutos e tente de novo."
Método de verificação: inspeção de customRules em auth.ts. Sem teste executado nesta revisão
Versões/configuração: better-auth 1.7.27; rateLimit.storage database; a regra só vale quando RATE_LIMIT_ATIVO está ligado
Evidência: '/sign-in/email': { window: 60, max: 5 }
```

# RNF02 — Uma pessoa, um vínculo

```text
RNF02 — Uma pessoa, um vínculo
Categoria: Produto (confiabilidade)
Escopo: vínculo da pessoa; addMember e responderPedido; RF02 e RF03
Exigência: a mesma pessoa não entra duas vezes
Métrica/critério de aceitação: a chave primária é (organizacaoId, userId). addMember transforma a violação em 409 "Este usuário já é membro da organização." No aceite do pedido, essa violação é ignorada e o pedido fica ACEITO
Método de verificação: inspeção de schema.prisma (@@id) e dos dois métodos. Sem teste contra o MySQL nesta revisão
Versões/configuração: as mesmas do RNF01
Evidência: @@id([organizacaoId, userId]); catch de UNIQUE_VIOLATION em addMember
```

# RNF03 — Teto de um gerente e dois moderadores

```text
RNF03 — Teto de um gerente e dois moderadores
Categoria: Produto (confiabilidade)
Escopo: updateMemberRole; LIMITE_POR_PAPEL; RF03
Exigência: no máximo um gerente e dois moderadores. A contagem não inclui a pessoa cujo papel está sendo trocado
Métrica/critério de aceitação: a troca que passaria do teto responde 409 "Esta organização já possui o máximo de 1 gerente(es)." ou "Esta organização já possui o máximo de 2 moderador(es)." e não grava o papel
Método de verificação: inspeção de LIMITE_POR_PAPEL e assertRoleCapacity. Sem teste automatizado executado nesta revisão
Versões/configuração: as mesmas do RNF01
Evidência: GERENTE: 1 e MODERADOR: 2; AppError 409 antes do update quando count >= limit
```

