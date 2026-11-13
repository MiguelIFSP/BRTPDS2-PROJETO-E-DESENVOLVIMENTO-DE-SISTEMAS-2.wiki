Classes
Tipo de modelo: persistência Prisma. O diagrama mostra os modelos envolvidos no histórico de reuniões realizadas e na presença do usuário. ReuniaoRegistro relaciona o usuário à reunião e armazena os horários de entrada e saída. Para fazer parte do histórico, a reunião deve estar com status REALIZADA e ter um registro de presença do usuário.

Os models não têm métodos. Os módulos abaixo exportam objetos ou componentes, não classes de domínio, e por isso ficam fora do desenho.
<img width="1006" height="647" alt="REUNIAO" src="https://github.com/user-attachments/assets/510b3a36-1d79-4226-a0b2-61806128b94e" />

<html>
<body>
<!--StartFragment-->
Classe/modelo ou módulo | Camada | Responsabilidade | Atributos e operações relevantes | Caminho no código
-- | -- | -- | -- | --
Reuniao | Persistência | Reunião que pode aparecer no histórico após ser realizada | titulo, data, horaInicio, horaFim, status | sistema/api/prisma/schema.prisma
ReuniaoRegistro | Persistência | Presença do usuário na reunião | reuniaoId, userId, entradaAt, saidaAt; chave única reuniaoId_userId | sistema/api/prisma/schema.prisma
User | Persistência | Usuário associado ao registro de presença | id, name | sistema/api/prisma/schema.prisma
StatusReuniao | Persistência (enum) | Situação da reunião | AGENDADA, REALIZADA, CANCELADA | sistema/api/prisma/schema.prisma
reuniaoController | Controller (objeto) | Trata as requisições e respostas da API | listMine, checkIn, checkOut | sistema/api/src/controllers/reuniaoController.ts
reuniaoService (API) | Service (objeto) | Busca reuniões e registra entrada e saída | listMine, checkIn, checkOut | sistema/api/src/services/reuniaoService.ts
reuniaoService (app) | Service (objeto) | Chama os endpoints da API | listMine, checkIn, checkOut | sistema/better-meet/src/services/reuniaoService.ts
HistoricoReunioesScreen | Tela | Exibe as reuniões em que o usuário tem presença registrada | listMine; filtra itens com meuRegistro e ordena por data e horário | sistema/better-meet/src/app/(tabs)/(reunioes)/historico.tsx
ReuniaoCheckIn | Componente | Registra entrada e saída do usuário | checkIn, checkOut | sistema/better-meet/src/components/ReuniaoCheckIn.tsx

<!--EndFragment-->
</body>
</html>