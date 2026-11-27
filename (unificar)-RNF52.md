> **Consolidação concluída em 27/11/2026. Documento histórico.**
> Referência vigente: [RNFS - Migração Expo 58](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RNFS-%E2%80%90-Migra%C3%A7%C3%A3o-Expo-58). Este endereço foi mantido para preservar links. O rótulo no nome não é mais pendência.
> O texto abaixo é uma versão anterior e não é a especificação atual.

<details>
<summary>Consultar texto histórico - não vigente</summary>

# RNF52 — Ausência de regressão nos testes automatizados

```text
RNF52 — Ausência de regressão nos testes automatizados
Categoria: Manutenibilidade
Escopo: suíte Jest do sistema/better-meet (src/**/__tests__)
Exigência: todos os testes automatizados existentes devem passar sobre o SDK 58, sem ter sido removido ou ignorado nenhum teste para isso
Métrica/critério de aceitação: 100% dos testes aprovados, 0 falhas, 0 testes ignorados (skipped)
Método de verificação: npx jest --ci em sistema/better-meet
Versões/configuração: jest 30.5.2; jest-expo 58.0.14; resolver "react-native-reanimated/jest/resolver" em package.json (chave jest)
Evidência: saída do Jest de 2026-11-13 na development: Test Suites: 23 passed, 23 total; Tests: 198 passed, 198 total; Time: 105.178 s
Resultado: Aprovado em 2026-11-13 para o better-meet. O management-better-meet/web não tem suíte de testes (sem Jest no package.json), então o critério não se aplica a ele
```

**Limitações:**

- Nenhum teste automatizado cobre `RootLayout`, `Stack.Protected` ou `NativeTabs` (busca por esses nomes nos arquivos de teste da `development` não retornou resultado em 2026-11-13). A troca de `AppGate` por `Stack.Protected` e a do caminho do `NativeTabs`, que são as mudanças de código mais sensíveis da migração, dependem de teste manual (RNF53). Essas mudanças foram **validadas em teste funcional no Android**, com resultado aprovado, segundo Bruno Soares Machado (CT-RNF53-02 a CT-RNF53-04; sem log nem captura de tela).
- A quantidade de testes foi de 155 (registro anterior do AI-DLC, em 18 suítes) para 161 (20 suítes, na feature, em 2026-11-12) e para 198 (23 suítes, na `development`). A diferença vem de testes de outras funcionalidades que a `development` recebeu, como votações. Não é efeito da migração.
- A quantidade de testes ignorados é zero na saída (`198 passed, 198 total`).


</details>
