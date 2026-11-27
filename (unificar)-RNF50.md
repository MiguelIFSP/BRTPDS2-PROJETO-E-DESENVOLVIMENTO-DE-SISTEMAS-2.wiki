> **Consolidação concluída em 27/11/2026. Documento histórico.**
> Referência vigente: [RNFS - Migração Expo 58](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RNFS-%E2%80%90-Migra%C3%A7%C3%A3o-Expo-58). Este endereço foi mantido para preservar links. O rótulo no nome não é mais pendência.
> O texto abaixo é uma versão anterior e não é a especificação atual.

<details>
<summary>Consultar texto histórico - não vigente</summary>

# RNF50 — Compatibilidade com o Expo SDK 58

```text
Incremento: 3
Escopo: RF01 a RF03
Responsável(eis): Bruno Soares Machado
Categoria: Compatibilidade
Exigência: todos os pacotes do SDK do Expo declarados no package.json de cada app devem estar na versão exata que o SDK 58 exige, e a versão do framework (expo, react-native, react, expo-router) deve ser a do SDK 58
Métrica/critério de aceitação: expo-doctor com 20 de 20 checagens aprovadas, sem "Patch version mismatches", em cada um dos dois apps
Método de verificação: npx expo-doctor em cada app; leitura do package.json e do package.json de cada pacote em node_modules
Versões/configuração: ver tabela abaixo (package.json e node_modules da development, commit 80ec6e5). app.json: web.output = "static" nos dois apps
Evidência: saída do expo-doctor de 2026-11-13: "20/20 checks passed. No issues detected!" nos dois apps
Resultado: Aprovado em 2026-11-13 (na development). Reprovado em 2026-11-12 (no commit 0320831 da feature), antes do commit ee65540
```

**Versões confirmadas** (instaladas na `development`, lidas de `node_modules`):

| Pacote | `better-meet` | `web` |
|---|---|---|
| expo | 58.0.25 | 58.0.25 |
| expo-router | 58.0.31 | 58.0.31 |
| react-native | 0.88.1 | 0.88.1 |
| react | 19.3.0 | 19.3.0 |
| react-native-gesture-handler | 3.3.0 | — (declarado ~3.3.0) |
| react-native-reanimated | 4.7.1 | — (declarado 4.7.1) |
| react-native-worklets | 0.13.0 | — (declarado 0.13.0) |
| jest / jest-expo | 30.5.2 / 58.0.14 | Não há |
| typescript | 6.0.3 | 6.0.3 |

**Histórico do resultado.** Em 2026-11-12, no commit `0320831` da feature, o `expo-doctor` aprovou 19 de 20 checagens nos dois apps. A que falhou era "Check that packages match versions required by installed Expo SDK", só por **diferença de patch**: o SDK 58 publicou patches depois de 2026-11-07, data da migração. Eram 7 pacotes abaixo do esperado no `better-meet` (`expo`, `expo-constants`, `expo-font`, `expo-linking`, `expo-router`, `expo-splash-screen` e `expo-symbols`) e 10 no `web` (os mesmos 7, mais `@expo/ui`, `expo-status-bar` e `expo-web-browser`). O commit `ee65540` ("Atualização patches requeridos pelo Expo 58"), já na `development`, subiu `expo` para ~58.0.25, `expo-router` para ~58.0.31, `expo-linking` para ~58.0.17, `expo-splash-screen` para ~58.0.14 e `expo-symbols` para ~58.0.5, e o resultado passou a 20 de 20. `expo-constants` e `expo-font` continuam declarados em ~58.0.15 e ~58.0.11, e o `package-lock.json` resolve 58.0.16 e 58.0.12, que são as versões que o `expo-doctor` exige.

**Limitação:** a árvore completa de dependências (`npm ls` sem limite de profundidade) não foi verificada.


</details>
