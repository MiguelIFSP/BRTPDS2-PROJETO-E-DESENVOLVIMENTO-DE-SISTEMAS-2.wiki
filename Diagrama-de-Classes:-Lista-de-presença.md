# Diagrama de Classes: Lista de presença

## Descrição

A implementação é uma prévia com dados fictícios e versões em memória. O diagrama é um resumo conceitual: os membros ficam dentro do `snapshot`, e as marcações manuais ficam separadas.

## Diagrama

```mermaid
classDiagram
    class ListaPresenca {
        +number id
        +number versao
        +string status
        +object snapshot
        +MarcacaoPresenca[] marcacoes
    }
    class MembroListaPresenca {
        +number userId
        +string nome
        +string email
        +string papel
        +string entrada
        +string saida
        +number permanenciaSegundos
        +string status
    }
    class MarcacaoPresenca {
        +number usuarioId
        +string status
        +string observacao
    }
    ListaPresenca "1" *-- "0..*" MembroListaPresenca : snapshot.membros
    ListaPresenca "1" *-- "0..*" MarcacaoPresenca : revisao
    MarcacaoPresenca "0..1" --> "1" MembroListaPresenca : corresponde
```

## Dicionário de dados

| Classe              | Campo                                    | Tipo              | Descrição                                               |
| ------------------- | ---------------------------------------- | ----------------- | ------------------------------------------------------- |
| ListaPresenca       | `id`, `reuniaoId`, `comissaoId`          | Número            | Identificadores internos da versão e da origem.         |
| ListaPresenca       | `versao`, `status`                       | Número / texto    | Número da versão e tipo `PARCIAL` ou `FINAL`.           |
| ListaPresenca       | `geradoPor`, `geradoEm`                  | Objeto / data ISO | Autor (ID anulável e nome) e instante de referência.    |
| ListaPresenca       | `observacoes`                            | Texto ou nulo     | Observação geral, até 2.000 caracteres.                 |
| ListaPresenca       | `snapshot`                               | Objeto            | Cabeçalho da reunião, membros e totais originais.       |
| ListaPresenca       | `marcacoes`                              | Lista opcional    | Revisões manuais, no máximo uma por pessoa.             |
| MembroListaPresenca | `userId`, `nome`, `email`, `papel`       | Número / textos   | Identificação e papel do participante na comissão.      |
| MembroListaPresenca | `entrada`, `saida`                       | Data ISO ou nulo  | Horários registrados; nulo indica horário desconhecido. |
| MembroListaPresenca | `permanenciaSegundos`                    | Número            | Tempo consolidado, sem duplicar intervalos sobrepostos. |
| MembroListaPresenca | `status`                                 | Texto             | Situação calculada a partir da origem.                  |
| MembroListaPresenca | `atrasado`, `saiuAntes`, `saidaPendente` | Booleanos         | Condições dos registros originais.                      |
| MarcacaoPresenca    | `usuarioId`, `status`                    | Número / texto    | Pessoa incluída na lista e presença escolhida.          |
| MarcacaoPresenca    | `observacao`                             | Texto opcional    | Observação individual, até 2.000 caracteres.            |

Os status individuais são `PRESENTE`, `ATRASADO`, `SAIU_ANTES`, `AUSENTE` e `SEM_RESPOSTA`. A marcação prevalece na apresentação e no resumo, preservando o snapshot original. Sem marcação, vale o status calculado.
