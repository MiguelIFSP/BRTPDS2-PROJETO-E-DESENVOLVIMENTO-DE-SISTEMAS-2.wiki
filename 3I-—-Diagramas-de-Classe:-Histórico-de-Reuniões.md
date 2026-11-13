Classes
Tipo de modelo: persistência Prisma. O diagrama mostra os modelos envolvidos no histórico de reuniões realizadas e na presença do usuário. ReuniaoRegistro relaciona o usuário à reunião e armazena os horários de entrada e saída. Para fazer parte do histórico, a reunião deve estar com status REALIZADA e ter um registro de presença do usuário.

Os models não têm métodos. Os módulos abaixo exportam objetos ou componentes, não classes de domínio, e por isso ficam fora do desenho.
<img width="1006" height="647" alt="REUNIAO" src="https://github.com/user-attachments/assets/510b3a36-1d79-4226-a0b2-61806128b94e" />

| Classe/modelo | Camada | Responsabilidade | Atributos e operações relevantes | Caminho no código |
|---|---|---|---|---|
| `Reuniao` | Persistência | Reunião que pode aparecer no histórico | `titulo`, `data`, `horaInicio`, `horaFim`, `status` | `sistema/api/prisma/schema.prisma` |
| `ReuniaoRegistro` | Persistência | Registro da presença do usuário na reunião | `reuniaoId`, `userId`, `entradaAt`, `saidaAt`; chave única `reuniaoId_userId` | `sistema/api/prisma/schema.prisma` |
| `User` | Persistência | Usuário associado ao registro de presença | `id`, `name` | `sistema/api/prisma/schema.prisma` |
| `StatusReuniao` | Persistência (enum) | Indica a situação da reunião | `AGENDADA`, `REALIZADA`, `CANCELADA` | `sistema/api/prisma/schema.prisma` |
| `reuniaoController` | Controller (objeto) | Recebe as requisições e devolve as respostas | `listMine`, `checkIn`, `checkOut` | `sistema/api/src/controllers/reuniaoController.ts` |
| `reuniaoService` (API) | Service (objeto) | Busca reuniões e registra entrada e saída | `listMine`, `checkIn`, `checkOut` | `sistema/api/src/services/reuniaoService.ts` |
| `reuniaoService` (app) | Service (objeto) | Chama a API | `listMine`, `checkIn`, `checkOut`, com `token` | `sistema/better-meet/src/services/reuniaoService.ts` |
| `HistoricoReunioesScreen` | Tela | Exibe reuniões em que o usuário tem presença registrada | Carrega com `listMine` e filtra por `meuRegistro` | `sistema/better-meet/src/app/(tabs)/(reunioes)/historico.tsx` |
| `ReuniaoCheckIn` | Componente | Registra a entrada e a saída do usuário | `handleCheckIn`, `handleCheckOut` | `sistema/better-meet/src/components/ReuniaoCheckIn.tsx` |

**Observação:** no código atual, a tela filtra reuniões com presença registrada, mas não filtra pelo status `REALIZADA`.