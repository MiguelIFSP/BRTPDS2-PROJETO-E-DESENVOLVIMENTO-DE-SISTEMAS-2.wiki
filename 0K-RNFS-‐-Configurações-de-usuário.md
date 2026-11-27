```text
Incremento: 1
Escopo: RNF04 a RNF05
Responsável(eis): Miguel Augusto Baptista
Fontes: sistema/api/src/lib/auth.ts; sistema/api/src/lib/senhaLegada.ts; sistema/api/prisma/schema.prisma
```

# RNF04 — Senha gravada com scrypt

```text
RNF04 — Senha gravada com scrypt
Categoria: Externo (legal — privacidade e segurança)
Escopo: Account.password; troca de senha e redefinição; RF04 e RF05
Exigência: a senha da conta não fica em texto puro. A gravação nova usa scrypt. Uma senha antiga em SHA-256 de 64 caracteres hexadecimais, sem sal, só é aceita no primeiro login e é reescrita em scrypt
Métrica/critério de aceitação: hashSenha chama hashPassword de better-auth/crypto. A coluna fica em Account.password, não em User
Método de verificação: inspeção de auth.ts, senhaLegada.ts e do model Account. Sem teste executado nesta revisão
Versões/configuração: better-auth 1.7.27
Evidência: hashPassword importado de better-auth/crypto; ramo de senha legada em senhaLegada.ts
```

# RNF05 — Teto da recuperação de senha

```text
RNF05 — Teto da recuperação de senha
Categoria: Externo (legal — privacidade e segurança)
Escopo: POST /api/auth/request-password-reset e POST /api/auth/reset-password; RF05
Exigência: o pedido do link aceita no máximo três tentativas em 15 minutos. A gravação da senha nova aceita no máximo cinco na mesma janela
Métrica/critério de aceitação: a tentativa acima do teto responde 429. O app mostra "Muitas tentativas. Aguarde alguns minutos e tente de novo."
Método de verificação: inspeção de customRules em auth.ts. Sem teste executado nesta revisão
Versões/configuração: better-auth 1.7.27; rateLimit.storage database; a regra só vale quando RATE_LIMIT_ATIVO está ligado
Evidência: '/request-password-reset': { window: 900, max: 3 }; '/reset-password': { window: 900, max: 5 }
```
