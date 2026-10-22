# Requisitos Não Funcionais: Lista de presença

Data: 22/10/2026. Escopo: prévia funcional da lista de presença e núcleos de consolidação e marcação preparados para integração.

Este documento descreve critérios de qualidade da implementação entregue. O histórico é temporário, com dados fictícios, e a tela não chama a API de lista de presença. Cada critério informa como verificá-lo; isso não significa que toda a verificação manual tenha sido executada em aparelho físico.

## RNF-LP01 — Consistência dos dados consolidados

**Categoria:** confiabilidade e exatidão dos dados.

O resultado original da consolidação deve satisfazer, em todos os resultados válidos:

- `presentes + atrasados + sairamAntes + ausentes = aceitos`;
- quantidade de linhas de participantes = `aceitos + semResposta`;
- cada usuário aparece no máximo uma vez;
- convidados que recusaram ficam fora das linhas e dos totais.

Os totais originais descrevem os registros recebidos. As marcações manuais não reescrevem esses valores.

**Verificação:** testes do núcleo com convites aceitos, pendentes e recusados, combinações dos cinco status e lista vazia. Origem: `consolidateListaPresenca` e seus testes na API. Relacionado a RF-LP01.

## RNF-LP02 — Exatidão do cálculo de permanência

**Categoria:** confiabilidade do cálculo temporal.

A permanência deve ser não negativa, em segundos inteiros, e resultar da união dos intervalos de participação observados. Intervalos sobrepostos não podem duplicar tempo. O limite superior da observação é o menor instante entre a geração e o fim previsto da reunião.

Entradas anteriores ao início contam como tempo registrado. Uma sessão aberta pode ser limitada para o cálculo, mas sua saída continua nula e indicada como pendente. Entradas posteriores ao instante de observação não podem produzir presença naquela versão.

**Verificação:** testes com sobreposição, saída nula, reentrada, entrada anterior ao início e datas nos limites. Exemplo: 09h50–10h30 e 10h20–10h45 totalizam 3.300 segundos. Relacionado a RF-LP01.

## RNF-LP03 — Idioma e comunicação com o usuário

**Categoria:** usabilidade.

Os rótulos, status, mensagens, confirmações e textos compartilhados devem estar em português do Brasil. A interface deve distinguir marcação manual, registros originais e saída pendente, permitindo interpretar a lista sem conhecer os contratos técnicos.

**Verificação:** inspeção da tela, editor, diálogos, feedback, texto e CSV. Conferir, por exemplo, “Sem resposta”, “Saiu antes” e “Salvar lista simulada”. Relacionado a RF-LP02, RF-LP03, RF-LP04 e RF-LP06.

## RNF-LP04 — Identificação e isolamento da demonstração

**Categoria:** transparência e isolamento funcional.

A tela e as saídas compartilhadas devem identificar os dados como fictícios. Abrir, marcar, salvar ou consultar a prévia não pode gravar reuniões, convites, registros de participação ou listas reais. A funcionalidade não deve chamar os métodos HTTP de lista de presença enquanto usa os exemplos locais.

Ao sair e voltar à tela, o reset de foco restaura os dois exemplos iniciais e descarta o histórico temporário. A prévia não pode ser apresentada como lista oficial nem como comprovação de autorização no servidor.

**Verificação:** conferir a origem dos exemplos, o `useFocusEffect`, o estado do hook e a ausência de chamadas ao `listaPresencaService` pela tela. Essa restrição se refere à feature de lista de presença; não descreve o tráfego dos demais módulos do aplicativo. Relacionado a RF-LP02 e RF-LP03.

## RNF-LP05 — Preservação das versões anteriores

**Categoria:** integridade do histórico local.

Salvar uma revisão deve produzir uma nova versão, sem alterar os campos de versões anteriores. Cabeçalho, participantes, totais e marcações copiados para a revisão devem ser objetos independentes da versão de origem.

Uma revisão baseada em versão parcial deve conservar seu tipo e o instante de referência dos registros, sem apresentar a cópia como uma nova coleta da reunião. Essa integridade vale durante a sessão da prévia; não representa persistência após recarregar ou reabrir a tela.

**Verificação:** comparar as versões antes e depois de salvar; modificar a cópia em teste e confirmar que a origem permanece idêntica. Origem: `useListaPresencaPreview` e seus testes. Relacionado a RF-LP03.

## RNF-LP06 — Identificação compreensível dos participantes

**Categoria:** usabilidade e apresentação dos dados.

A interface deve identificar pessoas por nome e e-mail e apresentar seu papel na comissão. O usuário não deve digitar IDs internos nem vê-los como conteúdo da lista, mensagens ou rótulos de ação. Os IDs podem existir nos contratos internos para associar registros e marcações.

**Verificação:** percorrer visualização, editor, seleção de versões, texto e CSV; conferir que a identificação de cada pessoa é compreensível sem consultar o banco. Relacionado a RF-LP02, RF-LP04 e RF-LP06.

## RNF-LP10 — Manutenibilidade e conformidade técnica

**Categoria:** manutenibilidade.

O código da feature deve manter TypeScript estrito e não introduzir `any`. A tela deve coordenar o fluxo; o hook deve manter as versões locais; schemas devem concentrar validação; utilitários devem concentrar cálculos e formatação. Os núcleos preparados na API devem poder ser testados sem banco, Express ou dados reais.

A interface deve usar os componentes e os tokens de tema do projeto, com textos acessíveis em português e controles de toque de pelo menos 44 × 44 pixels, conforme o guia. A preparação dos contratos não deve exigir recriar os módulos de reunião, convite ou participação.

**Verificação:** leitura da separação entre arquivos; TypeScript, ESLint e Prettier dos subsistemas; testes unitários com dados fictícios; inspeção dos controles e componentes de interface. Relacionado a todos os requisitos implementados da feature.

## RNF-LP11 — Integridade da revisão manual e do resumo

**Categoria:** integridade e confiabilidade.

A marcação manual deve complementar o snapshot sem alterar convite, entrada, saída, permanência, flags ou totais originais. Cada lote deve admitir somente uma marcação por pessoa e recusar pessoas que não pertençam à lista.

O resumo deve contar cada participante uma vez. `PRESENTE`, `ATRASADO` e `SAIU_ANTES` contam como comparecimento; `AUSENTE` e `SEM_RESPOSTA` mantêm contadores próprios. Deve valer:

- `presentes + ausentes + semResposta = convidados` no resumo;
- `adesao = Math.round(presentes / convidados * 100)` quando houver pessoas;
- `adesao = 0` quando a lista estiver vazia.

Trocar de versão com alterações pendentes deve exigir confirmação. Compartilhar e exportar devem usar a versão salva e permanecer indisponíveis enquanto existir rascunho.

**Verificação:** testes do editor, hook, schemas, utilitários de resumo e núcleo de marcações; cenários de cancelamento e confirmação de descarte. O teste do núcleo backend não substitui a verificação de uma API integrada. Relacionado a RF-LP03, RF-LP04 e RF-LP06.

## RNF-LP12 — Compatibilidade e segurança do CSV

**Categoria:** compatibilidade e proteção do conteúdo exportado.

O CSV deve usar UTF-8 com BOM, separador `;`, final de linha CRLF e escape de aspas, separadores e quebras de linha. Textos livres que possam ser interpretados como fórmula devem receber proteção com apóstrofo, inclusive quando houver espaços antes de `=`, `+`, `-` ou `@`, ou prefixos de tabulação e quebra de linha.

O navegador deve oferecer o arquivo da versão salva e liberar a URL temporária após o uso. No dispositivo móvel, a implementação deve abrir o compartilhamento do sistema com o conteúdo CSV como texto. Isso não equivale à criação de um arquivo CSV nativo.

**Verificação:** testes com nomes e observações acentuados, aspas, ponto e vírgula, quebras de linha e prefixos de fórmula; inspeção do download e compartilhamento por plataforma. A compatibilidade com um aplicativo específico de planilha precisa de verificação própria. Relacionado a RF-LP04.

## Critérios dependentes da integração futura

Os identificadores abaixo são preservados para manter a referência ao documento consolidado, mas não representam capacidades entregues pela prévia:

| Código   | Critério previsto                                                                     | Dependência                                                                                                  |
| -------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| RNF-LP07 | Geração real em até três segundos para até 50 convidados, com medição registrada.     | Dados reais, API integrada e ambiente de desempenho definido. Não foi medida na prévia.                      |
| RNF-LP08 | Leitura e geração protegidas na API, sem exposição de dados a usuários sem permissão. | Autenticação e autorização no servidor. A prévia não comprova respostas `401` ou `403` de lista de presença. |
| RNF-LP09 | Ausência de duplicidade de `reuniaoId, versao` na persistência.                       | Modelo, chave única, transação e testes de concorrência em banco exclusivo de teste.                         |

## Evidências e documentos relacionados

Os testes já realizados, comandos e limites estão registrados no [relatório da lista de presença](../../../RELATORIO_LISTA_PRESENCA.md). As contagens são evidências da execução indicada no relatório, sem afirmar que todos os critérios manuais deste documento foram verificados em todos os dispositivos.

- [Requisitos funcionais no formulário padrão](Requisitos-Funcionais-Geracao-de-lista-de-presenca.md).
- [Classes e dicionário de dados](Diagrama-de-Classes-Lista-de-presenca.md).
- [Modelo relacional proposto e dicionário](Diagrama-Relacional-Lista-de-presenca.md).
- [Sequências dos requisitos](Diagramas-de-Sequencia-Lista-de-presenca.md).
