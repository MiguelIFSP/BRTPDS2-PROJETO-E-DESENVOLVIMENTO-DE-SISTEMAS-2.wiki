> **Consolidação concluída em 27/11/2026. Documento histórico.**
> Referência vigente: [RNFS - Migração Expo 58](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RNFS-%E2%80%90-Migra%C3%A7%C3%A3o-Expo-58). Este endereço foi mantido para preservar links. O rótulo no nome não é mais pendência.
> O texto abaixo é uma versão anterior e não é a especificação atual.

<details>
<summary>Consultar texto histórico - não vigente</summary>

# RNF54 — Ambiente de execução (Node)

```text
RNF54 — Ambiente de execução (Node)
Categoria: Compatibilidade
Escopo: ambiente de desenvolvimento e de build dos apps Expo
Exigência: a versão do Node usada deve atender ao campo engines do react-native 0.88.1 instalado
Métrica/critério de aceitação: versão do Node dentro de "^22.13.0 || ^24.3.0 || >= 26.0.0"
Método de verificação: node -v e leitura de engines em node_modules/react-native/package.json
Versões/configuração: react-native 0.88.1 exige "^22.13.0 || ^24.3.0 || >= 26.0.0"; Node v24.15.0 na máquina de verificação
Evidência: node -v = v24.15.0; engines do react-native 0.88.1 lido do pacote instalado (2026-11-12, mesma versão de react-native na development)
Resultado: Aprovado em 2026-11-13
```


</details>
