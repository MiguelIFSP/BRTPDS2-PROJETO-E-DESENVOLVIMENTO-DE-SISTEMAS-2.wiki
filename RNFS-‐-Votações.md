```text
Incremento: 3
Escopo: RNF08 a RNF09
Responsável(eis): Cauê Watanabe de Campos
Fontes: sistema/api/src/services/votacaoService.ts; sistema/api/prisma/schema.prisma
```

# RNF08 — Um voto por pessoa em cada votação

```text
RNF08 — Um voto por pessoa em cada votação
Categoria: Produto (confiabilidade)
Escopo: VotacaoVoto; votacaoService.vote; RF19
Exigência: a mesma pessoa não tem duas linhas de voto na mesma votação. Se a votação permite troca, o voto seguinte atualiza opcaoId. Se não permite, o segundo voto é recusado
Métrica/critério de aceitação: a chave única é (votacaoId, userId). Com troca, o caminho usa upsert. Sem troca, a violação da chave responde 409 "Esta votação não permite alterar o voto."
Método de verificação: inspeção de schema.prisma e de vote. Sem teste contra o MySQL nesta revisão
Versões/configuração: @prisma/client 7.10.0
Evidência: @@unique([votacaoId, userId]); upsert quando permiteTrocaVoto; catch de UNIQUE_VIOLATION quando a troca está desligada
```

# RNF09 — Votação secreta não mostra quem votou

```text
RNF09 — Votação secreta não mostra quem votou
Categoria: Externo (legal — privacidade e segurança)
Escopo: apresentar; tipo SECRETA; RF17
Exigência: na votação secreta, nenhuma resposta liga o voto à pessoa. O nome só sai na votação aberta, para quem gere a reunião, e só quando os totais estão visíveis
Métrica/critério de aceitação: votantes entra na opção apenas se mostrarTotais, podeGerir e tipo ABERTA. A lista da reunião devolve o voto da própria pessoa só como votei, sem a opção escolhida
Método de verificação: inspeção de apresentar e de listByReuniao. Sem teste executado nesta revisão
Versões/configuração: as mesmas do RNF08
Evidência: mostrarVotantes exige TipoVotacao.ABERTA; o select da lista filtra votos por userId e devolve só votei
```
