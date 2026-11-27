# RNF51 — Qualidade estática do código migrado

```text
RNF51 — Qualidade estática do código migrado
Categoria: Manutenibilidade
Escopo: todo o código TypeScript de sistema/better-meet/src e sistema/management-better-meet/web/src
Exigência: o código deve compilar com o compilador TypeScript e passar no ESLint do Expo do SDK 58, sem erros nem avisos
Métrica/critério de aceitação: tsc --noEmit com código de saída 0 e expo lint com código de saída 0, sem avisos, nos dois apps
Método de verificação: npx tsc --noEmit e npm run lint (expo lint) em cada app, em um clone limpo
Versões/configuração: typescript 6.0.3 nos dois apps; eslint-config-expo ~58.0.4 nos dois apps; eslint ^9.0.0 (better-meet) e ^9.39.5 (web)
Evidência: saída dos comandos de 2026-11-13 na development. better-meet: tsc saída 0 e lint saída 0. web: lint saída 0 e tsc saída 2, com um único erro: src/constants/theme.ts(6,8): error TS2882: Cannot find module or type declarations for side-effect import of '@/global.css'. Depois da correção (src/expo-types.d.ts), tsc do web com saída 0 sem o expo-env.d.ts (equivalente a um clone limpo, mas feito na árvore de trabalho, não em um clone novo), e lint com saída 0
Resultado: Aprovado em 2026-11-13, depois da correção do tsc do web (arquivo src/expo-types.d.ts). Antes dela, no commit 80ec6e5 da development, estava Reprovado só no caso CT-RNF51-03 (tsc do web em clone limpo); os outros três casos já estavam aprovados
```

**Causa do erro do `web` (corrigida).** O `tsconfig.json` do `web` inclui `expo-env.d.ts`, que é quem carrega `expo/types`. Esse pacote declara os módulos `*.css` (`declare module '*.css';` em `node_modules/expo/types/global.d.ts`), e o `src/constants/theme.ts` faz `import '@/global.css'`. O `expo-env.d.ts` é gerado pelo `expo start` e está no `.gitignore`, então um clone limpo não o tem, o TypeScript não conhece a declaração e acusa TS2882. O erro não era do código, e sim de uma etapa que o projeto não documentava nem automatizava.

**Correção aplicada em 2026-11-13:** foi versionado `sistema/management-better-meet/web/src/expo-types.d.ts`, com o mesmo conteúdo do arquivo gerado, sob um nome que o `.gitignore` não ignora e que o `include` `**/*.ts` já alcança:

```ts
/// <reference types="expo/types" />
```

Verificação depois da correção, na árvore de trabalho da `development` (sobre o commit `dd0721f`, com a correção ainda sem commit no momento do teste; ela foi commitada depois, em `6e4b743`): sem o `expo-env.d.ts` (cenário de clone limpo), o `tsc --noEmit` do `web` passou de saída 2 (TS2882) para **saída 0**; com o `expo-env.d.ts` presente (máquina de quem roda `expo start`), continua saída 0; o `npm run lint` do `web` segue com saída 0. A alternativa `declare module '*.css';` também passou nos dois cenários, mas declara só o CSS e não carrega os demais tipos do Expo, por isso não foi a escolhida.

**Limitação:** o ESLint do `web` usa só a base `eslint-config-expo`. As regras adicionais do `GUIA_DE_CODIFICACAO.md` (por exemplo `no-explicit-any`, `consistent-type-imports` e `no-restricted-imports`), que o `better-meet` aplica, não estão ligadas no `web`, e o código atual do `web` as violaria (segundo as notas do AI-DLC do web; não reconferido). A aprovação do lint no `web` vale para a configuração atual.
