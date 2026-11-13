### UC22 — Consultar histórico de reuniões

- **Objetivo:** visualizar as reuniões em que o usuário participou e registrou presença.
- **Atores:** Usuário comum; Membro da comissão.
- **RF relacionado:** RF-HIST-01.
- **Gatilho:** acesso à tela de histórico na aba de reuniões.
- **Entradas:** `Authorization`; token JWT.
- **Pré-condições (deste UC):** conta autenticada.
- **Fluxo principal:**
  1. `HistoricoReunioesScreen` chama `reuniaoService.listMine`.
  2. O app envia `GET /reunioes/minhas`.
  3. A API responde 200 com as reuniões relacionadas ao usuário.
  4. A tela exibe somente as reuniões que possuem `meuRegistro`.
- **Fluxos alternativos e erros:** lista vazia mostra "Você ainda não participou de nenhuma reunião." Falha de rede exibe uma mensagem de erro.
- **Pós-condições (deste UC):** nenhuma gravação.
- **Relações UML:** só as associações com os dois atores.
- **Rastreabilidade:** `HistoricoReunioesScreen` e `reuniaoService.listMine`.

### UC23 — Registrar entrada

- **Objetivo:** registrar a entrada do usuário em uma reunião.
- **Atores:** Usuário comum; Membro da comissão.
- **RF relacionado:** RF-HIST-01. RN-HIST-03, RN-HIST-04 e RN-HIST-06.
- **Gatilho:** toque em **Confirmar presença**.
- **Entradas:** `reuniaoId`; `Authorization`.
- **Pré-condições (deste UC):** usuário autenticado; reunião existente e vinculada ao usuário; reunião com status `AGENDADA`.
- **Fluxo principal:**
  1. `ReuniaoCheckIn` chama `reuniaoService.checkIn`.
  2. O app envia `POST /reunioes/:id/entrar`.
  3. A API valida a reunião, o vínculo do usuário e o status.
  4. A API registra a entrada em `ReuniaoRegistro`.
  5. A resposta confirma o registro da presença.
- **Fluxos alternativos e erros:** 403 se o usuário não tiver vínculo com a reunião ou estiver com convite pendente; 404 se a reunião não existir; 409 se a reunião não estiver `AGENDADA`. Se já houver registro, a API responde 200 com `jaRegistrado: true`, sem duplicar a entrada.
- **Pós-condições (deste UC):** a entrada fica registrada uma única vez para o usuário e a reunião.
- **Relações UML:** só as associações com os dois atores.
- **Rastreabilidade:** `ReuniaoCheckIn` e `reuniaoService.checkIn`.

### UC24 — Registrar saída

- **Objetivo:** registrar a saída do usuário da reunião, mantendo o registro de entrada.
- **Atores:** Usuário comum; Membro da comissão.
- **RF relacionado:** RF-HIST-01. RN-HIST-05.
- **Gatilho:** toque em **Registrar saída**.
- **Entradas:** `reuniaoId`; `Authorization`.
- **Pré-condições (deste UC):** usuário autenticado; existe um registro de entrada do usuário na reunião.
- **Fluxo principal:**
  1. `ReuniaoCheckIn` chama `reuniaoService.checkOut`.
  2. O app envia `POST /reunioes/:id/sair`.
  3. A API verifica o registro de entrada.
  4. A API grava `saidaAt` no registro.
  5. A resposta confirma o registro da saída.
- **Fluxos alternativos e erros:** 403 se o usuário não tiver vínculo com a reunião; 404 se a reunião não existir; 409 se o usuário tentar sair sem ter registrado a entrada. Falha de rede exibe uma mensagem de erro.
- **Pós-condições (deste UC):** `saidaAt` fica preenchido e o registro de entrada permanece no histórico.
- **Relações UML:** só as associações com os dois atores.
- **Rastreabilidade:** `ReuniaoCheckIn` e `reuniaoService.checkOut`.