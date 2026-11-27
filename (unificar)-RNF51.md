> **Consolidação concluída em 27/11/2026. Documento histórico.**
> Referência vigente: [RNFS - Migração Expo 58](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RNFS-%E2%80%90-Migra%C3%A7%C3%A3o-Expo-58). Este endereço foi mantido para preservar links. O rótulo no nome não é mais pendência.
> O texto abaixo é uma versão anterior e não é a especificação atual.

<details>
<summary>Consultar texto histórico - não vigente</summary>

# RNF31 — Qualidade estática do código migrado

**Causa do erro do `web` (corrigida).** O `tsconfig.json` do `web` inclui `expo-env.d.ts`, que é quem carrega `expo/types`. Esse pacote declara os módulos `*.css` (`declare module '*.css';` em `node_modules/expo/types/global.d.ts`), e o `src/constants/theme.ts` faz `import '@/global.css'`. O `expo-env.d.ts` é gerado pelo `expo start` e está no `.gitignore`, então um clone limpo não o tem, o TypeScript não conhece a declaração e acusa TS2882. O erro não era do código, e sim de uma etapa que o projeto não documentava nem automatizava.

**Correção aplicada em 2026-11-13:** foi versionado `sistema/management-better-meet/web/src/expo-types.d.ts`, com o mesmo conteúdo do arquivo gerado, sob um nome que o `.gitignore` não ignora e que o `include` `**/*.ts` já alcança:

```ts
/// <reference types="expo/types" />
```

Verificação depois da correção, na árvore de trabalho da `development` (sobre o commit `dd0721f`, com a correção ainda sem commit no momento do teste; ela foi commitada depois, em `6e4b743`): sem o `expo-env.d.ts` (cenário de clone limpo), o `tsc --noEmit` do `web` passou de saída 2 (TS2882) para **saída 0**; com o `expo-env.d.ts` presente (máquina de quem roda `expo start`), continua saída 0; o `npm run lint` do `web` segue com saída 0. A alternativa `declare module '*.css';` também passou nos dois cenários, mas declara só o CSS e não carrega os demais tipos do Expo, por isso não foi a escolhida.

**Limitação:** o ESLint do `web` usa só a base `eslint-config-expo`. As regras adicionais do `GUIA_DE_CODIFICACAO.md` (por exemplo `no-explicit-any`, `consistent-type-imports` e `no-restricted-imports`), que o `better-meet` aplica, não estão ligadas no `web`, e o código atual do `web` as violaria (segundo as notas do AI-DLC do web; não reconferido). A aprovação do lint no `web` vale para a configuração atual.


</details>
