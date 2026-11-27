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

---

```text
Incremento: Entrega final
Escopo: RNF64
Responsável(eis): Bruno Soares Machado
Fontes: sistema/better-meet/src/utils/manualPdfHtml.ts; sistema/better-meet/src/utils/__tests__/manualPdf.test.ts
```

# RNF64 — Fidelidade textual do manual exportado

```text
RNF64 — Fidelidade textual do manual exportado
Categoria: Produto — confiabilidade
Escopo: documento gerado por buildManualPdfHtml e arquivo PDF exportado no Android, no iOS e na web
Exigência: o documento exportado deve conter, em formato de texto, todo o conteúdo textual do manual definido em MANUAL_USUARIO
Métrica/critério de aceitação: 100% dos títulos e introduções de capítulo, títulos de bloco, textos, passos, descrições e legendas de ilustração presentes no documento; no PDF gerado em cada uma das três plataformas, o texto pode ser selecionado e copiado
Método de verificação: CT-RNF64-01 (teste de unidade sobre o documento gerado) e CT-RNF64-02 (inspeção manual do PDF em cada plataforma)
Versões/configuração: expo-asset 58.0.21; expo-print 58.0.9; expo-sharing 58.0.23; expo-file-system 58.0.14; jest 30.5.2; jest-expo 58.0.15
Evidência: sistema/better-meet/src/utils/__tests__/manualPdf.test.ts
Resultado: Não executado de forma completa. CT-RNF64-01 passou em 2026-11-27; CT-RNF64-02 passou no Android (Samsung Galaxy S21+, Android 15, interface One UI 7.0), em teste de Bruno Soares Machado, e não foi executado no iOS nem na web
```
