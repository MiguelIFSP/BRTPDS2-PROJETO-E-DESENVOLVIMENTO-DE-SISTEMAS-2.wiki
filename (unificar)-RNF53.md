> **Consolidação concluída em 27/11/2026. Documento histórico.**
> Referência vigente: [RNFS - Migração Expo 58](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RNFS-%E2%80%90-Migra%C3%A7%C3%A3o-Expo-58). Este endereço foi mantido para preservar links. O rótulo no nome não é mais pendência.
> O texto abaixo é uma versão anterior e não é a especificação atual.

<details>
<summary>Consultar texto histórico - não vigente</summary>

# RNF53 — Execução em Android e iOS

```text
RNF53 — Execução em Android e iOS
Categoria: Compatibilidade
Escopo: aplicativo better-meet (Android e iOS) e painel management-better-meet/web (navegador)
Exigência: o aplicativo deve iniciar, autenticar e navegar nas quatro abas, em um dispositivo Android e em um dispositivo iOS, sobre o SDK 58, com o mesmo comportamento anterior à migração; o painel web deve abrir e permitir login de administrador
Métrica/critério de aceitação: os casos CT-RNF53-01 a CT-RNF53-06 com resultado obtido igual ao esperado, sem erro vermelho (red box) e sem erro de console no painel web
Método de verificação: teste manual guiado em dispositivo físico ou emulador, via Expo Go ou development build; passo a passo em testes_migracao_expo_58.md
Versões/configuração: expo 58.0.25; react-native 0.88.1; expo-router 58.0.31; Testes realizados no Samsung Galaxy S21+ rodando o Android 15
Evidência: Android: execução informada como aprovada por Bruno Soares Machado, sem log nem captura de tela; Foi testado em 2026-11-13, no aparelho Samsung Galaxy S21+, rodando o Android 15, via Expo Go para SDK 58. Painel web: testado e validado em 2026-11-07, no Chrome, segundo Bruno Soares Machado, sem log nem captura de tela. Esse teste é anterior ao commit ee65540 (2026-11-13), que atualizou os patches do SDK 58, e à correção do tsc (6e4b743), e não foi repetido depois. iOS: nenhuma, por falta de acesso a um dispositivo iOS. O commit 9527c1b registrava "sem testes práticos", e a lista de verificação manual dos aidlc-docs do app (41 itens) não foi usada como evidência
Resultado: Aprovado no Android (CT-RNF53-01 a CT-RNF53-05) e no painel web (CT-RNF53-06); Não executado no iOS (sem acesso a dispositivo)
```

O slide do Incremento 3 diz que o aplicativo será executado em um dispositivo Android e um iOS. O **Android** foi testado e aprovado (2026-11-13), e o **painel web foi testado e validado** (2026-11-07, antes da atualização de patches do `ee65540`).

**Limitação:** não tivemos acesso a um dispositivo iOS para realizar o teste. Por isso os casos CT-RNF53-01 a CT-RNF53-05 não foram executados no iOS, e o comportamento do app nesse sistema não foi verificado.


</details>
