```text
Incremento: 3
Escopo: RNF14
Responsável(eis): Miguel Augusto Baptista
Fontes: sistema/better-meet/src/utils/firstAccessWelcome.ts; sistema/better-meet/src/app/login.tsx; sistema/better-meet/src/components/PrimeiroAcessoDialog.tsx
```

# RNF14 — A apresentação do manual aparece uma vez neste aparelho

```text
RNF14 — A apresentação do manual aparece uma vez neste aparelho
Categoria: Produto (usabilidade)
Escopo: AsyncStorage; primeiro login; RF29
Exigência: a apresentação Bem-vindo ao Better Meet! aparece só no primeiro login da conta nesta instalação. Aceitar ou fechar grava que ela já foi vista. Outro aparelho não recebe essa marca
Métrica/critério de aceitação: a chave é better-meet:first-access-welcome:<id da conta>. Sem valor, o primeiro login grava pending. O diálogo só abre com pending. Fechar ou aprender grava done. Um login seguinte com done não abre o diálogo
Método de verificação: inspeção de firstAccessWelcome.ts, login.tsx e PrimeiroAcessoDialog. Sem teste executado nesta revisão
Versões/configuração: @react-native-async-storage/async-storage; a marca não vai para a API
Evidência: markFirstAccessWelcomeOnFirstLogin só grava quando o valor atual é nulo; clearFirstAccessWelcomePending grava done; isFirstAccessWelcomePending compara com pending
```
