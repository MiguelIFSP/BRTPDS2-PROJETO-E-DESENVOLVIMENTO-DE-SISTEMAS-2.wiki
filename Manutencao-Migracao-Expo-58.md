# Manutenção: migração para o Expo SDK 58

## Descrição

Esta página registra a manutenção "Migração para a SDK 58 do Expo", prevista no Incremento 3. Não é uma funcionalidade nova: o aplicativo mobile (`better-meet`) e o painel web de gestão (`management-better-meet/web`) foram migrados do SDK 57 para o SDK 58 do Expo, e o comportamento visível do sistema deve continuar o mesmo. O principal impacto da migração é a compatibilidade, a manutenibilidade e a portabilidade, e por isso ela é descrita por requisitos não funcionais (RNF50 a RNF54), sem requisito funcional nem caso de uso.

A migração atualizou as dependências do SDK nos dois aplicativos (entre elas expo 58, react 19.3, react-native 0.88 e expo-router 58), ajustou o código do aplicativo mobile aos tipos do React Native 0.88 e ao novo caminho de importação das abas nativas, substituiu a proteção de rotas do aplicativo mobile por `Stack.Protected` e acrescentou ao painel web a configuração do ESLint e a correção da hidratação do tema. Nenhum arquivo de schema, migration ou serviço das APIs foi alterado pela migração.

## Requisitos não funcionais

Os requisitos abaixo constam na página [Requisitos](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Requisitos).

**RNF50 - Compatibilidade com o Expo SDK 58.** Os pacotes do SDK declarados em cada aplicativo devem estar nas versões exigidas pelo SDK 58, incluindo expo, react-native, react e expo-router. O critério de aceitação é o `expo-doctor` com 20 de 20 checagens aprovadas nos dois aplicativos. Situação: aprovado depois da atualização de patches do SDK 58 na `development`.

**RNF51 - Qualidade estática do código migrado.** O código deve compilar com o TypeScript e passar no ESLint do Expo, sem erros nem avisos, nos dois aplicativos. Situação: aprovado depois da correção da compilação do painel web em clone limpo (arquivo `src/expo-types.d.ts`).

**RNF52 - Ausência de regressão nos testes automatizados.** Todos os testes automatizados do aplicativo mobile devem passar sobre o SDK 58, sem teste removido ou ignorado. O painel web não tem suíte de testes, e o critério não se aplica a ele. Situação: aprovado no aplicativo mobile.

**RNF53 - Execução em Android e iOS.** O aplicativo mobile deve iniciar, autenticar e navegar nas quatro abas em um dispositivo Android e em um iOS, com o mesmo comportamento anterior à migração, e o painel web deve abrir e permitir o login do administrador. Situação: aprovado no Android e no painel web; o iOS não foi executado, por falta de acesso a um dispositivo iOS.

**RNF54 - Ambiente de execução (Node).** A versão do Node deve atender ao campo `engines` do react-native 0.88.1 (`^22.13.0 || ^24.3.0 || >= 26.0.0`). Situação: aprovado.

## Elementos não aplicáveis

Por se tratar de uma migração de versão, sem funcionalidade nova, os elementos abaixo não foram produzidos. A justificativa é que os artefatos sem impacto são justificados em vez de repetidos, o que foi aceito pelo professor (informado por um dos responsáveis).

| Elemento | Existe? | Justificativa |
|---|---|---|
| Requisito funcional (RF) | Não | Nenhum RF novo e nenhum RF alterado: a migração não acrescenta nem remove ação do usuário. A decisão "quem não tem login vai para a tela de login" mudou de implementação, mas continua igual para o usuário; o número do RF de autenticação do aplicativo ao qual ela pertence não foi localizado nos documentos [A CONFIRMAR: número do RF]. |
| Caso de uso e tabela de atores | Não | Nenhum caso de uso novo ou alterado. Sem caso de uso novo, não há ficha de caso de uso nem tabela de atores neste incremento. |
| Diagrama de casos de uso | Não | Sem caso de uso novo ou alterado, um diagrama deixaria elipses sem caso de uso correspondente. |
| Entradas, origem, saída, destino e ação do usuário (formato da página de RF) | Não | Não há funcionalidade nova nem alteração de ação do usuário; o comportamento visível do sistema deve permanecer o mesmo. |
| Diagrama de classes e dicionário de classes | Não | A migração não criou nem alterou classe, atributo, operação ou relação de domínio. O que mudou nos tipos é de nível de biblioteca (`ScrollViewInstance` e `TextInputInstance`, tipos do React Native usados em referências), sem representação em modelo de domínio, de persistência ou de classes da implementação. Os objetos exportados citados (`useAuthStore`, `useThemeStore`, `authService`) não são classes e não tiveram o contrato alterado. |
| Diagrama relacional e dicionário de dados | Não | Nenhum arquivo de `schema.prisma` ou de migration foi alterado pela migração, e as APIs de dados, de monitoramento e de gestão não foram alteradas. As tabelas de votação que aparecem no mesmo intervalo de commits vieram da `development` e pertencem ao requisito de votações. Os dados fora do banco são a sessão do aplicativo no `AsyncStorage` (chave `better-meet-auth`) e o tema do painel web (chave `management-better-meet-theme`), sem alteração de chave. |
| Diagrama de sequência de requisito novo | Não | Não há requisito novo. Existem dois diagramas de sequência dos fluxos cuja implementação mudou (proteção de rotas do aplicativo mobile e hidratação do tema no painel web), mantidos na documentação do repositório e fora do escopo desta Wiki neste momento. Troca de versões, do caminho de importação das abas nativas e de tipos não altera o fluxo de execução e não tem diagrama. |
| Alteração de endpoints e das APIs | Não | A API de dados, a API de monitoramento e o servidor de gestão não foram alterados pela migração. |

As mudanças que vieram nos mesmos commits da migração, mas que não fazem parte dela (por exemplo, promoção e rebaixamento de membros da comissão, votações e tema salvo na conta pelo painel web), pertencem aos requisitos próprios e não são descritas aqui.
