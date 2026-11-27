```text
Incremento: 1
Escopo: RF26 a RF28
Responsável(eis): Breno Nobre de Souza
Fontes: sistema/better-meet/src/app/(tabs)/(reunioes)/historico.tsx; sistema/better-meet/src/components/ReuniaoCheckIn.tsx; sistema/api/src/services/presencaService.ts; sistema/api/src/services/reuniaoService.ts
```

Este bloco é o histórico da própria presença e o registro que o alimenta. A pessoa vê as reuniões em que entrou. A entrada e a saída usam o código de presença e a confirmação do aparelho. Não é a lista consolidada, a ata nem a votação.

# Atores

| Ator | Tipo | Generalização | Responsabilidade | Evidência |
|---|---|---|---|---|
| Usuário | Humano | Nenhuma | Vê o próprio histórico: reuniões que criou ou em que aceitou o convite, e só as que têm presença | `listMine`; filtro `meuRegistro` |
| Administrador | Humano | Nenhuma | Vê o próprio histórico, pela mesma rota. Não vê o histórico de outra pessoa | `Role.ADMIN`; `listMine` não testa o papel |
| Membro da comissão | Humano | Nenhuma | Registra a própria entrada e a própria saída com o código. Qualquer papel da equipe serve | `loadAccess` em `presencaService` |

## Diagrama

<img width="361" height="301" alt="image" src="https://github.com/user-attachments/assets/a7abdc89-7a4a-46a7-9320-139f3f1ab3bd" />


# UC26 - Consultar o histórico de reuniões

- **Objetivo:** ver, da mais recente para a mais antiga, as reuniões em que a própria presença foi registrada.
- **Atores:** Usuário e Administrador, cada um na própria conta.
- **RF relacionado:** RF26.
- **Gatilho:** toque em **Histórico de reuniões** na aba Reuniões.
- **Entradas:** sessão. Não há filtro na API.
- **Pré-condições (deste caso):** conta autenticada.
- **Fluxo principal:**
  1. `HistoricoReunioesScreen` chama `reuniaoService.listMine`.
  2. A API responde 200 com as reuniões criadas pela pessoa ou com convite `ACEITO`.
  3. A tela descarta as que não têm `meuRegistro` e ordena por data e hora, da mais nova para a mais antiga.
  4. Cada card mostra o título, o horário, a comissão e "Presença registrada em `<data>`".
- **Fluxos alternativos e erros:** sem token, a tela não chama a API e mostra a lista vazia. Lista vazia mostra "Você ainda não participou de nenhuma reunião." Falha na carga mostra "Não foi possível carregar seu histórico de reuniões."
- **Pós-condições (deste caso):** nenhuma gravação. O toque no card abre a reunião.
- **Relações UML:** associação com Usuário e com Administrador.
- **Rastreabilidade:** `reuniaoService.listMine`;

# UC27 - Registrar a própria entrada

- **Objetivo:** gravar a entrada da própria pessoa, com o código de presença.
- **Atores:** Membro da comissão.
- **RF relacionado:** RF27. RNF12 e RNF13.
- **Gatilho:** toque em **Entrar na Reunião** e confirmação **Confirmar presença**.
- **Entradas:** código de seis dígitos; id da reunião; sessão.
- **Pré-condições (deste caso):** a pessoa está na equipe da comissão, cuja organização está aceita. É o criador da reunião ou tem convite `ACEITO`. A reunião está agendada e o horário de término ainda não passou. O relógio já chegou ao início.
- **Fluxo principal:**
  1. O diálogo pede o código. No aparelho, a biometria ou a senha confirma a identidade. No navegador, a confirmação é o próprio diálogo.
  2. `checkIn` envia `POST /api/reunioes/:id/entrar`.
  3. A API grava `ReuniaoRegistro` com `entradaAt`. O aviso mostra "Presença confirmada." O selo passa a **Presença ativa**.
- **Fluxos alternativos e erros:** código vazio ou fora de seis dígitos fica no campo. Código errado, 400 "Código de presença inválido. Confira com o administrador da comissão." Fora da equipe, 403 "Você não é membro desta comissão." Sem convite aceito e sem ser o criador, 403 "O participante precisa aceitar o convite da reunião." Organização não aceita, 409 "A organização da comissão ainda não foi aprovada." Antes do início, 400 "Não é possível registrar entrada/saída antes do início da reunião." Reunião cancelada, 409 "Não é possível registrar presença em reunião cancelada." Reunião já terminada, 409 "Esta reunião já terminou; solicite o registro ao administrador da comissão." Ata já finalizada, 409 "A ata já foi finalizada; não é possível adicionar presenças." Entrada repetida responde 200 "Sua presença já está registrada nesta reunião." e não cria outra linha.
- **Pós-condições (deste caso):** existe um registro dessa pessoa nessa reunião. A reunião passa a aparecer no histórico.
- **Relações UML:** associação com o Membro da comissão.
- **Rastreabilidade:** `presencaService.checkIn`;

# UC28 - Registrar a própria saída

- **Objetivo:** gravar a saída da própria pessoa, com o mesmo código.
- **Atores:** Membro da comissão.
- **RF relacionado:** RF28. RNF12 e RNF13.
- **Gatilho:** toque em **Registrar saída** e confirmação **Confirmar presença**.
- **Entradas:** código de seis dígitos; id da reunião; sessão.
- **Pré-condições (deste caso):** os mesmos vínculos da entrada. Já existe o registro de entrada. A saída ainda não foi gravada.
- **Fluxo principal:**
  1. O diálogo pede o código e a confirmação do aparelho, ou a confirmação do navegador.
  2. `checkOut` envia `POST /api/reunioes/:id/sair`.
  3. A API grava `saidaAt`. O aviso mostra "Saída registrada." O selo passa a **Saída registrada**.
- **Fluxos alternativos e erros:** sem entrada, 409 "Registre sua entrada antes de sair da reunião." Código errado usa a mesma mensagem da entrada. Saída repetida responde 200 "Sua saída já está registrada nesta reunião." e conserva o primeiro horário.
- **Pós-condições (deste caso):** o mesmo registro ganha `saidaAt`. A entrada não muda.
- **Relações UML:** associação com o Membro da comissão.
- **Rastreabilidade:** `presencaService.checkOut`;
