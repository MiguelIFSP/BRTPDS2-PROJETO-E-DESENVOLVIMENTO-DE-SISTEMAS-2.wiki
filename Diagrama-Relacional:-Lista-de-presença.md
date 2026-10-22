# Diagrama Relacional: Lista de presença

## Descrição

Proposta para guardar as versões da lista; ainda não foi implantada. `User` e `Comissao` são referências existentes. A reunião é uma referência externa, a integrar com o módulo do colega.

## Diagrama

```mermaid
erDiagram
    User o|--o{ ListaPresenca : gera
    Comissao ||--o{ ListaPresenca : possui
    User {
        Int id PK
    }
    Comissao {
        Int id PK
    }
    ListaPresenca {
        Int id PK
        Int reuniaoId "referencia externa"
        Int comissaoId FK
        Int geradoPorId FK "anulavel"
        String geradoPorNome
        DateTime geradoEm
        Int versao
        StatusListaPresenca status
        String observacoes "anulavel"
        Json snapshot
        Json marcacoes
    }
```

Uma comissão possui várias versões. Um usuário pode gerar várias listas, e a referência ao autor pode ser nula. Cada versão pertence a uma reunião.

## Dicionário de dados

| Campo de ListaPresenca | Tipo          | Descrição                                                                   |
| ---------------------- | ------------- | --------------------------------------------------------------------------- |
| `id`                   | Int           | Chave primária (PK), autoincrementada.                                      |
| `reuniaoId`            | Int           | Identificador da reunião externa.                                           |
| `comissaoId`           | Int           | Chave estrangeira (FK) para `Comissao.id`.                                  |
| `geradoPorId`          | Int ou nulo   | FK para `User.id`; identifica o autor.                                      |
| `geradoPorNome`        | String        | Nome do autor preservado na versão.                                         |
| `geradoEm`             | DateTime      | Instante de referência da geração.                                          |
| `versao`               | Int           | Número positivo crescente por reunião.                                      |
| `status`               | Enum proposto | `PARCIAL` ou `FINAL`.                                                       |
| `observacoes`          | Texto ou nulo | Observação geral com até 2.000 caracteres.                                  |
| `snapshot`             | JSON          | Cabeçalho, membros e totais originais preservados.                          |
| `marcacoes`            | JSON          | Revisões com pessoa, status e observação opcional; vazio quando não houver. |

O par `(reuniaoId, versao)` deve ser único. As marcações permanecem separadas do snapshot e usam `PRESENTE`, `ATRASADO`, `SAIU_ANTES`, `AUSENTE` ou `SEM_RESPOSTA`.
