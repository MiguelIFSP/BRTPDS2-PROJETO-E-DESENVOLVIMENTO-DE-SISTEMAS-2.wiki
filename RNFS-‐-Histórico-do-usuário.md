```text
Incremento: 1
Escopo: RNF12 a RNF13
Responsável(eis): Breno Nobre de Souza
Fontes: sistema/api/src/services/presencaService.ts; sistema/api/src/routes/reuniaoRoutes.ts; sistema/api/src/middlewares/rateLimitMiddleware.ts; sistema/api/prisma/schema.prisma
```

# RNF12 — Uma pessoa, um registro de presença

```text
RNF12 — Uma pessoa, um registro de presença
Categoria: Produto (confiabilidade)
Escopo: ReuniaoRegistro; checkIn e checkOut; RF27 e RF28
Exigência: a mesma pessoa não tem duas entradas na mesma reunião. Repetir a entrada devolve o registro existente. A saída grava o horário na mesma linha e, se repetida, conserva o primeiro
Métrica/critério de aceitação: a chave única é (reuniaoId, userId). A segunda entrada responde 200 "Sua presença já está registrada nesta reunião." A segunda saída responde 200 "Sua saída já está registrada nesta reunião."
Método de verificação: inspeção de schema.prisma e de presencaService.register. Sem teste contra o MySQL nesta revisão
Versões/configuração: @prisma/client 7.10.0
Evidência: @@unique([reuniaoId, userId]); checkIn devolve jaRegistrado quando a linha existe; checkOut não altera saidaAt já preenchido
```

# RNF13 — No máximo vinte registros de presença por minuto

```text
RNF13 — No máximo vinte registros de presença por minuto
Categoria: Externo (legal — privacidade e segurança)
Escopo: POST /api/reunioes/:id/entrar e POST /api/reunioes/:id/sair; RF27 e RF28
Exigência: a entrada e a saída aceitam no máximo vinte tentativas na janela de 60 segundos, por IP
Métrica/critério de aceitação: a tentativa acima do teto responde 429 "Muitas tentativas. Tente novamente em <segundos> segundos."
Método de verificação: inspeção de limitePresenca em reuniaoRoutes.ts. Sem teste executado nesta revisão
Versões/configuração: express-rate-limit; a regra fica desligada em desenvolvimento e liga em produção ou com RATE_LIMIT_ENABLED=true
Evidência: criarLimite(60, 20) nas rotas entrar e sair
```
