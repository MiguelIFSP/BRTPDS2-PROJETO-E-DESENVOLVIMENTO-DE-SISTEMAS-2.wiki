# Classes

**Tipo de modelo:** persistência Prisma. O diagrama mostra as três tabelas novas e só os campos de `Reuniao` e `User` usados na autorização. As outras relações desses models foram omitidas. `StatusConviteReuniao` não é coluna da votação: o service filtra `ConviteReuniao.status`.

<img width="381" height="662" style="text-align: center;" alt="image" src="https://github.com/user-attachments/assets/c35281f1-f7ca-48bf-8af0-dbf74dacc5ec" />

Os models não têm métodos. Os módulos abaixo exportam objetos, não classes, e por isso ficam fora do desenho.

| Classe/modelo | Camada | Responsabilidade | Atributos e operações relevantes | Caminho no código |
|---|---|---|---|---|
| `Votacao` | Persistência | Uma votação de uma reunião | `titulo`, `encerrada`, `criadoPorUserId` | `schema.prisma` |
| `VotacaoOpcao` | Persistência | Texto escolhível, na ordem de criação | `texto`, `ordem` | `schema.prisma` |
| `VotacaoVoto` | Persistência | Escolha de uma pessoa | `opcaoId`, `userId` | `schema.prisma` |
| `Role` | Persistência (enum) | Separa Administrador e Usuário comum | `ADMIN`, `USER` | `schema.prisma` |
| `votacaoController` | Controller (objeto) | Valida id e corpo e devolve o status | `listByReuniao`, `create`, `getById`, `vote`, `close`, `delete` | `votacaoController.ts` |
| `votacaoService` (API) | Service (objeto) | Autoriza e grava | `acessoDaReuniao`, `listByReuniao`, `getById`, `create`, `vote`, `close`, `delete` | `api/src/services/votacaoService.ts` |
| `votacaoService` (app) | Service (objeto) | Chama a API | os mesmos nomes de operação, com `token` | `better-meet/src/services/votacaoService.ts` |
| `VotacoesDaReuniao` | Tela | Lista e cria | não é classe de domínio | `VotacoesDaReuniao.tsx` |
| `VotacaoDetalheScreen` | Tela | Exibe barras, voto, troca, encerramento e exclusão | usa `RNPoll` | `votacao/[id].tsx` |
