# Caso de Uso: Geração de lista de presença

Esta documentação descreve somente a implementação de **Geração de Lista de Presença**. O aplicativo apresenta uma prévia funcional com pessoas, reuniões e registros fictícios, versões temporárias em memória e aviso de demonstração. Não há gravação de listas no banco nem consulta de reuniões reais.

## Ator

| Ator                                              | Participação                                                                                                                                                                                                                   |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Usuário autenticado, denominado usuário da prévia | Acessa a tela pelo aplicativo, consulta os exemplos e simula a revisão de uma lista pelo administrador da comissão. O login é o acesso já existente no aplicativo; a prévia não verifica o papel de administrador no servidor. |

## Diagrama geral de casos de uso

```mermaid
flowchart LR
    U["«ator»<br/>Usuário autenticado<br/>(usuário da prévia)"]

    subgraph LP["Better Meet — Lista de presença: prévia funcional"]
        direction TB
        UC01(["UC-LP01<br/>Visualizar prévia da lista"])
        UC02(["UC-LP02<br/>Salvar revisão em versão local"])
        UC03(["UC-LP03<br/>Consultar histórico e compartilhar versão<br/>(texto ou CSV)"])
        UC04(["UC-LP04<br/>Marcar presença e revisar adesão"])
    end

    U --- UC01
    U --- UC02
    U --- UC03
    U --- UC04
```

As linhas representam a participação do ator. A marcação pode ser revisada antes do salvamento; compartilhar exige uma versão salva, sem alterações pendentes. Essas condições são descritas nos formulários, sem representar compartilhamento como uma etapa obrigatória de toda consulta ao histórico.

## Correspondência com os requisitos

| Caso de uso                                         | Requisito relacionado                                 | Resultado demonstrado                                                                                                               |
| --------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| UC-LP01 — Visualizar prévia da lista                | RF-LP02 — Apresentar a lista                          | Exibir cabeçalho, participantes, registros, status, observações e identificação da versão fictícia.                                 |
| UC-LP02 — Salvar revisão em versão local            | RF-LP03 — Salvar revisões em novas versões            | Validar e confirmar a revisão; criar versão temporária independente e preservar as anteriores.                                      |
| UC-LP03 — Consultar histórico e compartilhar versão | RF-LP03 e RF-LP04 — Compartilhar texto e exportar CSV | Selecionar versão salva; copiar ou compartilhar texto; baixar CSV no navegador ou compartilhar seu conteúdo textual no dispositivo. |
| UC-LP04 — Marcar presença e revisar adesão          | RF-LP06 — Marcar presença e acompanhar adesão         | Revisar os cinco status, registrar observações individuais e acompanhar pessoas, presentes e percentual de adesão.                  |

Os identificadores UC-LP01 a UC-LP04 e RF-LP01 a RF-LP06 são preservados da documentação consolidada. [Os formulários dos casos de uso e do requisito de processamento estão nos requisitos funcionais da lista de presença](Requisitos-Funcionais-Geracao-de-lista-de-presenca.md).

## Núcleo preparado e limites da entrega

**RF-LP01 — Consolidar presença** corresponde à função pura de consolidação no backend. Ela recebe a fonte e o instante de geração em memória e retorna um resultado independente, sem rede ou banco. Está preparada e testada separadamente; a tela de demonstração não a chama. Por isso, não aparece no diagrama como uma ação executável pelo usuário da prévia.

**RF-LP05 — Integrar futuramente** permanece fora dos casos de uso entregues. O service do aplicativo contém contratos HTTP preparados, mas não há endpoints, modelo Prisma, migração ou persistência de lista de presença. A integração deverá conectar os dados dos módulos dos colegas e validar as permissões na API. Os papéis previstos são administrador da comissão da reunião e administrador da plataforma; isso ainda não é uma autorização implementada nesta prévia.

Cadastro de reunião, convites, respostas, registros de entrada e saída, autenticação e recuperação de conta não são casos de uso desta implementação. PDF, assinatura digital, envio automático por e-mail e links públicos também não foram implementados.

Fonte do escopo e dos identificadores: [documentação consolidada da lista de presença](../lista_presenca.md). Formato dos formulários: [requisitos e casos de uso da entrega anterior](../../entrega2_Di1/requisitos_e_casos_de_uso.md).