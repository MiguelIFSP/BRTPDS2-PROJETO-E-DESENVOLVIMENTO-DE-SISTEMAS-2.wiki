# Diagrama de Classes: Lista de presença

Este documento descreve somente a implementação de **Geração de Lista de Presença**. A aplicação atual é uma prévia funcional com dados fictícios, revisão manual e versões em memória. O núcleo de consolidação da API recebe dados por um contrato independente; a prévia não o chama nem consulta reuniões reais.

O diagrama representa estruturas de dados e dependências. No código, elas são tipos TypeScript, objetos de serviço, hooks e funções; não são classes instanciáveis nem tabelas do banco. Os nomes `CabecalhoListaPresenca`, `ReuniaoNoSnapshot`, `IdentificacaoFonte`, `TotaisPresencaOrigem`, `AutorListaPresenca`, `ConvidadoPresencaSource` e `RegistroPresencaSource` identificam objetos aninhados para facilitar a leitura, sem afirmar que existem tipos exportados com esses nomes.

## Diagrama das versões e da revisão

```mermaid
classDiagram
    class HistoricoListaPresenca {
        +boolean podeGerar
        +ListaPresenca[] versoes
    }
    class ListaPresenca {
        +number id
        +number reuniaoId
        +number comissaoId
        +AutorListaPresenca geradoPor
        +string geradoEm
        +number versao
        +StatusListaPresenca status
        +string observacoes
        +string urlArquivo
        +ListaPresencaConsolidada snapshot
        +MarcacaoPresenca[] marcacoes
    }
    class AutorListaPresenca {
        +number id
        +string nome
    }
    class ListaPresencaConsolidada {
        +CabecalhoListaPresenca cabecalho
        +MembroListaPresenca[] membros
        +TotaisPresencaOrigem totais
        +StatusListaPresenca statusLista
    }
    class CabecalhoListaPresenca {
        +ReuniaoNoSnapshot reuniao
        +IdentificacaoFonte organizacao
        +IdentificacaoFonte comissao
    }
    class ReuniaoNoSnapshot {
        +number id
        +string titulo
        +string inicio
        +string fim
        +string local
        +string plataforma
    }
    class IdentificacaoFonte {
        +number id
        +string nome
    }
    class MembroListaPresenca {
        +number userId
        +string nome
        +string email
        +PapelComissao papel
        +string entrada
        +string saida
        +number permanenciaSegundos
        +StatusPresenca status
        +boolean atrasado
        +boolean saiuAntes
        +boolean saidaPendente
    }
    class TotaisPresencaOrigem {
        +number aceitos
        +number semResposta
        +number presentes
        +number atrasados
        +number sairamAntes
        +number ausentes
    }
    class MarcacaoPresenca {
        +number usuarioId
        +StatusPresenca status
        +string observacao
    }
    class ResumoPresenca {
        <<derivado>>
        +number convidados
        +number presentes
        +number ausentes
        +number semResposta
        +number adesao
    }
    HistoricoListaPresenca "1" o-- "0..*" ListaPresenca : versoes
    ListaPresenca "1" *-- "1" AutorListaPresenca : geradoPor
    ListaPresenca "1" *-- "1" ListaPresencaConsolidada : snapshot
    ListaPresenca "1" *-- "0..*" MarcacaoPresenca : marcacoes
    ListaPresencaConsolidada "1" *-- "1" CabecalhoListaPresenca
    ListaPresencaConsolidada "1" *-- "0..*" MembroListaPresenca
    ListaPresencaConsolidada "1" *-- "1" TotaisPresencaOrigem
    CabecalhoListaPresenca "1" *-- "1" ReuniaoNoSnapshot
    CabecalhoListaPresenca "1" *-- "2" IdentificacaoFonte : organizacao e comissao
    MarcacaoPresenca "0..1" --> "1" MembroListaPresenca : usuarioId corresponde a userId
    ResumoPresenca ..> MembroListaPresenca : conta status efetivo
    ResumoPresenca ..> MarcacaoPresenca : prioriza revisao manual
```

Cada versão contém exatamente um snapshot e zero ou mais marcações; cada pessoa pode ter no máximo uma marcação nessa versão. O snapshot pode conter zero membros. Os dois objetos `IdentificacaoFonte` têm o mesmo formato, mas representam uma organização e uma comissão diferentes. `ResumoPresenca` é recalculado; não é uma relação persistida. O diagrama resume os tipos base; campos anuláveis e opcionais estão identificados nos dicionários.

## Diagrama do contrato de origem e das operações

```mermaid
classDiagram
    class ReuniaoPresencaSource {
        <<contrato externo>>
        +number id
        +string titulo
        +Date inicio
        +Date fim
        +string local
        +string plataforma
        +boolean cancelada
        +IdentificacaoFonte organizacao
        +IdentificacaoFonte comissao
        +ConvidadoPresencaSource[] convidados
    }
    class IdentificacaoFonte {
        +number id
        +string nome
    }
    class ConvidadoPresencaSource {
        +number userId
        +string nome
        +string email
        +PapelComissao papel
        +RespostaConvite resposta
        +RegistroPresencaSource[] registros
    }
    class RegistroPresencaSource {
        +Date entrada
        +Date saida
    }
    class NucleoConsolidacao {
        <<funcoes puras>>
        +consolidateListaPresenca(source, geradoEm) ListaPresencaConsolidada
        +applyMarcacoesPresenca(snapshot, anteriores, novas) MarcacaoPresenca[]
    }
    class OperacoesMarcacaoApp {
        <<funcoes puras>>
        +getStatusPresenca(membro, marcacoes) StatusPresenca
        +getResumoPresenca(membros, marcacoes) ResumoPresenca
        +mergeMarcacoesPresenca(membros, anteriores, novas) MarcacaoPresenca[]
        +formatListaPresencaCsv(lista) string
    }
    class ControlePreview {
        <<hook local>>
        +useListaPresencaPreview()
        +generateVersion(data)
        +selectVersion(id)
        +resetPreview()
    }
    class ListaPresencaServiceApp {
        <<contrato HTTP preparado>>
        +listByReuniao(token, reuniaoId) Promise
        +generate(token, reuniaoId, data) Promise
        +save(token, reuniaoId, data) Promise
    }
    ReuniaoPresencaSource "1" *-- "2" IdentificacaoFonte : organizacao e comissao
    ReuniaoPresencaSource "1" *-- "0..*" ConvidadoPresencaSource
    ConvidadoPresencaSource "1" *-- "0..*" RegistroPresencaSource
    NucleoConsolidacao ..> ReuniaoPresencaSource : recebe sem modificar
    ControlePreview ..> OperacoesMarcacaoApp : mescla revisao local
```

`RespostaConvite` é apenas um nome explicativo para a união literal do campo `resposta`; não existe um novo enum de banco com esse nome. `NucleoConsolidacao`, `OperacoesMarcacaoApp` e `ControlePreview` agrupam operações para representação UML. O service HTTP do app está preparado, mas seus endpoints não estão implementados na API nem são usados pela prévia. A fonte é fornecida pelo futuro módulo de reuniões do colega; este contrato não cadastra reuniões, convites ou sessões.

## Convenções e domínios

Nos dicionários, **obrigatório** significa que a propriedade existe no objeto; isso não impede um valor `null` quando o tipo o permite. **Opcional** significa que a propriedade pode não existir. Arrays obrigatórios podem estar vazios. IDs são internos, inteiros positivos e seguros; não são solicitados por digitação nem exibidos como conteúdo da lista.

| Domínio                                        | Valores e significado                                                                                                                          |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `StatusListaPresenca`                          | `PARCIAL`: geração anterior ao fim previsto; `FINAL`: geração no fim ou depois. Final não garante que todas as saídas tenham sido registradas. |
| `StatusPresenca` / `StatusMembroListaPresenca` | `PRESENTE`, `ATRASADO`, `SAIU_ANTES`, `AUSENTE`, `SEM_RESPOSTA`. Nomes equivalentes nos tipos do app e da API.                                 |
| `PapelComissao`                                | `ADMINISTRADOR`, `FACILITADOR`, `SECRETARIO`, `MEMBRO`; reutiliza o domínio existente do projeto.                                              |
| Resposta do convite                            | `ACEITO`, `RECUSADO`, `PENDENTE`; campo do contrato recebido, sem tabela de convite criada pela feature.                                       |
| Instante serializado                           | `string` ISO 8601. A entrada do núcleo usa `Date`; comparação ocorre entre instantes, não entre textos formatados.                             |

## Dicionário de `ListaPresenca` e histórico

| Objeto / atributo                  | Tipo TypeScript                        | Obrigatoriedade       | Significado / restrição                                                                                                                                        |
| ---------------------------------- | -------------------------------------- | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ListaPresenca.id`                 | `number`                               | Obrigatório           | Identificador da versão; na prévia é fictício. Não é número de uma linha já persistida em banco.                                                               |
| `ListaPresenca.reuniaoId`          | `number`                               | Obrigatório           | Referência à reunião representada no snapshot. Na prévia não depende de reunião cadastrada.                                                                    |
| `ListaPresenca.comissaoId`         | `number`                               | Obrigatório           | Referência à comissão da reunião; acompanha o cabeçalho.                                                                                                       |
| `ListaPresenca.geradoPor`          | `{ id: number ou null; nome: string }` | Obrigatório           | Identificação histórica do autor. Na prévia é fictícia; a futura API deverá obter a identidade autenticada.                                                    |
| `geradoPor.id`                     | `number` ou `null`                     | Obrigatório, anulável | Identidade interna do autor; pode ser nula para manter o histórico após exclusão futura.                                                                       |
| `geradoPor.nome`                   | `string`                               | Obrigatório           | Nome copiado para a versão, independente da consulta atual ao usuário.                                                                                         |
| `ListaPresenca.geradoEm`           | `string`                               | Obrigatório           | Instante ISO de referência da versão. A revisão de uma parcial preserva o instante da origem; não funciona como trilha independente do horário de cada edição. |
| `ListaPresenca.versao`             | `number`                               | Obrigatório           | Numeração positiva crescente no histórico local; a garantia por reunião no banco é futura.                                                                     |
| `ListaPresenca.status`             | `StatusListaPresenca`                  | Obrigatório           | Tipo parcial/final da versão. A revisão conserva o tipo selecionado.                                                                                           |
| `ListaPresenca.observacoes`        | `string` ou `null`                     | Obrigatório, anulável | Observação geral; trim, até 2.000 caracteres. Vazio é normalizado para nulo ao salvar a revisão.                                                               |
| `ListaPresenca.urlArquivo`         | `string` ou `null`                     | Obrigatório, anulável | Campo reservado para futura exportação hospedada; não representa PDF ou link público implementado.                                                             |
| `ListaPresenca.snapshot`           | `ListaPresencaConsolidada`             | Obrigatório           | Cópia independente do cabeçalho, membros, totais e classificação originais.                                                                                    |
| `ListaPresenca.marcacoes`          | `MarcacaoPresenca[]`                   | Opcional              | Revisão separada dos registros originais; ausência equivale a nenhuma marcação.                                                                                |
| `HistoricoListaPresenca.podeGerar` | `boolean`                              | Obrigatório           | Autorização prevista na resposta HTTP futura; não é autorização real do servidor na prévia.                                                                    |
| `HistoricoListaPresenca.versoes`   | `ListaPresenca[]`                      | Obrigatório           | Coleção de versões retornada no contrato de consulta.                                                                                                          |

O hook local mantém `versoes: ListaPresenca[]` e `selectedId: number ou null`; devolve `selectedLista: ListaPresenca ou undefined`. Seus métodos criam cópias, selecionam versões existentes e restauram os exemplos no foco da tela. Não usa armazenamento durável. O campo `podeGerar` pertence ao contrato de integração, não ao estado retornado pelo hook.

## Dicionário do snapshot e do cabeçalho

| Objeto / atributo                      | Tipo TypeScript                | Obrigatoriedade       | Significado / restrição                                                          |
| -------------------------------------- | ------------------------------ | --------------------- | -------------------------------------------------------------------------------- |
| `ListaPresencaConsolidada.cabecalho`   | Objeto                         | Obrigatório           | Dados da reunião, organização e comissão copiados da fonte.                      |
| `ListaPresencaConsolidada.membros`     | `MembroListaPresenca[]`        | Obrigatório           | Inclui somente aceitos e pendentes, uma linha por usuário. Recusados ficam fora. |
| `ListaPresencaConsolidada.totais`      | Objeto                         | Obrigatório           | Contagens exclusivas de origem; não são recalculadas pelas marcações manuais.    |
| `ListaPresencaConsolidada.statusLista` | `StatusListaPresenca`          | Obrigatório           | Parcial antes do fim; final a partir do fim.                                     |
| `cabecalho.reuniao`                    | Objeto                         | Obrigatório           | Reunião conforme conhecida no instante da consolidação.                          |
| `cabecalho.reuniao.id`                 | `number`                       | Obrigatório           | Identidade da reunião de origem.                                                 |
| `cabecalho.reuniao.titulo`             | `string`                       | Obrigatório           | Título não vazio recebido da fonte.                                              |
| `cabecalho.reuniao.inicio`             | `string`                       | Obrigatório           | Instante inicial ISO 8601.                                                       |
| `cabecalho.reuniao.fim`                | `string`                       | Obrigatório           | Instante final ISO 8601, posterior ao início.                                    |
| `cabecalho.reuniao.local`              | `string` ou `null`             | Obrigatório, anulável | Informação de local físico; nulo quando ausente.                                 |
| `cabecalho.reuniao.plataforma`         | `string` ou `null`             | Obrigatório, anulável | Informação de plataforma on-line; nulo quando ausente.                           |
| `cabecalho.organizacao`                | `{ id: number; nome: string }` | Obrigatório           | Identidade e nome histórico da organização.                                      |
| `cabecalho.comissao`                   | `{ id: number; nome: string }` | Obrigatório           | Identidade e nome histórico da comissão.                                         |
| `IdentificacaoFonte.id`                | `number`                       | Obrigatório           | ID interno positivo da organização ou comissão representada.                     |
| `IdentificacaoFonte.nome`              | `string`                       | Obrigatório           | Nome não vazio copiado da fonte.                                                 |

O snapshot não contém a coleção bruta de sessões nem um campo independente de resposta do convite. Os detalhes necessários à apresentação são consolidados em cada membro. Alterações futuras na origem não reescrevem uma versão já gerada.

## Dicionário de `MembroListaPresenca` e totais de origem

| Objeto / atributo                         | Tipo TypeScript    | Obrigatoriedade       | Significado / restrição                                                                                                                                      |
| ----------------------------------------- | ------------------ | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `MembroListaPresenca.userId`              | `number`           | Obrigatório           | Usuário da origem; único dentro do snapshot.                                                                                                                 |
| `MembroListaPresenca.nome`                | `string`           | Obrigatório           | Nome não vazio preservado na versão.                                                                                                                         |
| `MembroListaPresenca.email`               | `string`           | Obrigatório           | E-mail não vazio copiado; o núcleo não cadastra nem altera esse endereço.                                                                                    |
| `MembroListaPresenca.papel`               | `PapelComissao`    | Obrigatório           | Papel da pessoa na comissão recebido da fonte.                                                                                                               |
| `MembroListaPresenca.entrada`             | `string` ou `null` | Obrigatório, anulável | Primeira entrada válida observada até a geração/fim; nula se não existir.                                                                                    |
| `MembroListaPresenca.saida`               | `string` ou `null` | Obrigatório, anulável | Última saída observada; nula quando não existe saída conhecida ou há sessão aberta.                                                                          |
| `MembroListaPresenca.permanenciaSegundos` | `number`           | Obrigatório           | Inteiro não negativo: união dos intervalos, sem duplicar sobreposições, limitada superiormente a `min(geradoEm, fim)`; entradas anteriores ao início contam. |
| `MembroListaPresenca.status`              | `StatusPresenca`   | Obrigatório           | Pendente resulta em `SEM_RESPOSTA`; aceito sem entrada em `AUSENTE`; com entrada, prioridade `SAIU_ANTES`, `ATRASADO`, `PRESENTE`.                           |
| `MembroListaPresenca.atrasado`            | `boolean`          | Obrigatório           | Primeira entrada válida posterior ao início, sem tolerância.                                                                                                 |
| `MembroListaPresenca.saiuAntes`           | `boolean`          | Obrigatório           | Última saída conhecida anterior ao fim, sem sessão aberta.                                                                                                   |
| `MembroListaPresenca.saidaPendente`       | `boolean`          | Obrigatório           | Existe entrada observada sem saída conhecida naquele instante; não inventa nem grava uma saída.                                                              |
| `totais.aceitos`                          | `number`           | Obrigatório           | Inteiro não negativo: quantidade de convites aceitos incluídos.                                                                                              |
| `totais.semResposta`                      | `number`           | Obrigatório           | Inteiro não negativo: quantidade de pendentes incluídos.                                                                                                     |
| `totais.presentes`                        | `number`           | Obrigatório           | Quantidade com status original `PRESENTE`, sem somar os outros status de comparecimento.                                                                     |
| `totais.atrasados`                        | `number`           | Obrigatório           | Quantidade com status original `ATRASADO`.                                                                                                                   |
| `totais.sairamAntes`                      | `number`           | Obrigatório           | Quantidade com status original `SAIU_ANTES`.                                                                                                                 |
| `totais.ausentes`                         | `number`           | Obrigatório           | Quantidade com status original `AUSENTE`.                                                                                                                    |

Invariantes do snapshot válido: `presentes + atrasados + sairamAntes + ausentes = aceitos`; `membros.length = aceitos + semResposta`. As flags preservam situações simultâneas de atraso e saída antecipada, embora o status principal seja exclusivo.

## Dicionário da revisão e do resumo

| Objeto / atributo                    | Tipo TypeScript      | Obrigatoriedade         | Significado / restrição                                                                                                          |
| ------------------------------------ | -------------------- | ----------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `MarcacaoPresenca.usuarioId`         | `number`             | Obrigatório             | Identifica um `membros[].userId` existente; não identifica o autor da revisão. Inteiro positivo seguro, sem duplicidade no lote. |
| `MarcacaoPresenca.status`            | `StatusPresenca`     | Obrigatório             | Um dos cinco status; prevalece na apresentação e no resumo da pessoa marcada.                                                    |
| `MarcacaoPresenca.observacao`        | `string`             | Opcional                | Nota individual com trim e no máximo 2.000 caracteres; vazio pode ser omitido na normalização da API.                            |
| `ResumoPresenca.convidados`          | `number`             | Obrigatório, derivado   | Quantidade de membros incluídos; não inclui recusados nem representa todos os convites brutos.                                   |
| `ResumoPresenca.presentes`           | `number`             | Obrigatório, derivado   | Quantidade cujo status efetivo é `PRESENTE`, `ATRASADO` ou `SAIU_ANTES`, uma vez por pessoa.                                     |
| `ResumoPresenca.ausentes`            | `number`             | Obrigatório, derivado   | Quantidade com status efetivo `AUSENTE`.                                                                                         |
| `ResumoPresenca.semResposta`         | `number`             | Obrigatório, derivado   | Quantidade com status efetivo `SEM_RESPOSTA`.                                                                                    |
| `ResumoPresenca.adesao`              | `number`             | Obrigatório, derivado   | Percentual inteiro de 0 a 100: `Math.round(presentes / convidados * 100)`; zero quando a lista está vazia.                       |
| `GerarListaPresencaData.observacoes` | `string`             | Opcional                | Observação geral; na revisão local, omitir conserva a anterior e enviar vazio a limpa.                                           |
| `GerarListaPresencaData.presencas`   | `MarcacaoPresenca[]` | Opcional no tipo do app | Lote de revisão. Na validação preparada da API para salvamento, `presencas` é obrigatório e pode estar vazio.                    |

O nome `presencas` identifica a entrada de salvamento; `marcacoes` identifica as escolhas guardadas na versão. São estruturas com os mesmos itens, usadas em posições diferentes. Marcações não substituem horários, duração, flags, resposta ao convite ou totais do snapshot. Sem marcação para uma pessoa, seu status efetivo é o original.

## Dicionário do contrato `ReuniaoPresencaSource`

| Objeto / atributo                   | Tipo TypeScript                | Obrigatoriedade       | Significado / restrição                                                                                                                                |
| ----------------------------------- | ------------------------------ | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ReuniaoPresencaSource.id`          | `number`                       | Obrigatório           | ID positivo seguro da reunião recebida.                                                                                                                |
| `ReuniaoPresencaSource.titulo`      | `string`                       | Obrigatório           | Texto não vazio.                                                                                                                                       |
| `ReuniaoPresencaSource.inicio`      | `Date`                         | Obrigatório           | Instante válido de início.                                                                                                                             |
| `ReuniaoPresencaSource.fim`         | `Date`                         | Obrigatório           | Instante válido posterior ao início.                                                                                                                   |
| `ReuniaoPresencaSource.local`       | `string` ou `null`             | Obrigatório, anulável | Informação física recebida, sem cadastro pela lista de presença.                                                                                       |
| `ReuniaoPresencaSource.plataforma`  | `string` ou `null`             | Obrigatório, anulável | Informação on-line recebida.                                                                                                                           |
| `ReuniaoPresencaSource.cancelada`   | `boolean`                      | Obrigatório           | `true` impede a consolidação.                                                                                                                          |
| `ReuniaoPresencaSource.organizacao` | `{ id: number; nome: string }` | Obrigatório           | ID positivo seguro e nome não vazio; contrato de identificação existente.                                                                              |
| `ReuniaoPresencaSource.comissao`    | `{ id: number; nome: string }` | Obrigatório           | ID positivo seguro e nome não vazio.                                                                                                                   |
| `ReuniaoPresencaSource.convidados`  | Array de objetos               | Obrigatório           | Zero ou mais convidados; IDs de usuário não podem se repetir.                                                                                          |
| `convidados[].userId`               | `number`                       | Obrigatório           | ID positivo seguro da pessoa recebida.                                                                                                                 |
| `convidados[].nome`                 | `string`                       | Obrigatório           | Nome não vazio.                                                                                                                                        |
| `convidados[].email`                | `string`                       | Obrigatório           | E-mail não vazio da origem.                                                                                                                            |
| `convidados[].papel`                | `PapelComissao`                | Obrigatório           | Um dos quatro papéis existentes.                                                                                                                       |
| `convidados[].resposta`             | União literal                  | Obrigatório           | `ACEITO`, `RECUSADO` ou `PENDENTE`.                                                                                                                    |
| `convidados[].registros`            | Array de objetos               | Obrigatório           | Zero ou mais sessões, incluindo saídas e retornos.                                                                                                     |
| `registros[].entrada`               | `Date`                         | Obrigatório           | Instante válido da entrada. Entradas posteriores à geração ou ao fim são ignoradas na consolidação.                                                    |
| `registros[].saida`                 | `Date` ou `null`               | Obrigatório, anulável | Nulo indica sessão aberta; quando preenchido deve ser válido e não anterior à entrada. Saída posterior à geração continua desconhecida naquela versão. |

O argumento `geradoEm: Date` é obrigatório em `consolidateListaPresenca`; o núcleo não consulta o relógio por conta própria. Fonte inválida ou cancelada é rejeitada sem modificar os dados recebidos. O núcleo e a aplicação de marcações não fazem autenticação, rede ou persistência.

## Fontes da implementação

- [Tipos e service do aplicativo](../../../sistema/better-meet/src/services/listaPresencaService.ts).
- [Marcações, resumo e CSV do aplicativo](../../../sistema/better-meet/src/utils/marcacoesPresenca.ts).
- [Controle da prévia](../../../sistema/better-meet/src/hooks/useListaPresencaPreview.ts).
- [Contrato e snapshot da API](../../../sistema/api/src/types/listaPresenca.ts).
- [Tipo da marcação da API](../../../sistema/api/src/types/marcacaoPresenca.ts).
- [Consolidação pura](../../../sistema/api/src/utils/consolidateListaPresenca.ts).
- [Aplicação pura de marcações](../../../sistema/api/src/utils/applyMarcacoesPresenca.ts).
- [Validação de salvamento preparada](../../../sistema/api/src/schemas/listaPresencaSchema.ts).
- [Diagrama relacional e dicionário](Diagrama-Relacional-Lista-de-presenca.md).
