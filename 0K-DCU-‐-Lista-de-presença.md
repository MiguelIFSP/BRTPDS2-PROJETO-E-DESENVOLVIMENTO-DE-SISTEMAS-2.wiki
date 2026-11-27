```text
Incremento: 1
Escopo: RF22 a RF25
Responsável(eis): Cauê Watanabe de Campos
Fontes: sistema/api/src/services/listaPresencaService.ts; sistema/api/src/services/permissaoReuniaoService.ts; sistema/better-meet/src/app/(tabs)/(reunioes)/lista-presenca.tsx; sistema/better-meet/src/components/presenca/ListaPresencaButton.tsx
```

Este bloco é a lista consolidada da reunião. O dono, o administrador da plataforma e o administrador da comissão consultam, marcam e exportam. A entrada e a saída com código ficam no histórico da reunião e aparecem aqui como horário registrado.

# Atores

| Ator | Tipo | Generalização | Responsabilidade | Evidência |
|---|---|---|---|---|
| Dono da reunião | Humano | Nenhuma | Abre a lista, marca presença, registra saída ou retorno e exporta o PDF | `criadoPorUserId`; `podeGerirReuniao` |
| Administrador | Humano | Nenhuma | Faz as mesmas quatro ações em qualquer reunião | `Role.ADMIN` |
| Administrador da comissão | Humano | Nenhuma | Faz as mesmas quatro ações nas reuniões da comissão | papel `ADMINISTRADOR` |

## Diagrama

<img width="379" height="293" alt="image" src="https://github.com/user-attachments/assets/6be15134-77b4-4332-9455-9b0860da5fc3" />

# UC22 - Consultar a lista de presença

- **Objetivo:** ver participantes, horários de entrada e saída, marcações e totais da reunião.
- **Atores:** Dono da reunião, Administrador e Administrador da comissão.
- **RF relacionado:** RF22. RNF10.
- **Gatilho:** toque em **Ver lista de presença** na reunião.
- **Entradas:** sessão; id da reunião.
- **Pré-condições (deste caso):** quem abre administra a reunião.
- **Fluxo principal:**
  1. A tela chama `listaPresencaService.listByReuniao`.
  2. A API responde 200 com o cabeçalho, os participantes e os totais.
  3. A tela mostra organização, comissão, local, participantes, presentes e ausentes marcados.
- **Fluxos alternativos e erros:** id inválido na tela mostra "A reunião informada é inválida." e não chama a API. 403 "Somente quem administra a reunião pode consultar e alterar a lista de presença." 404 "Reunião não encontrada." Lista sem gente mostra "Ainda não há participantes convidados para esta reunião."
- **Pós-condições (deste caso):** nenhuma gravação. Quem recusou o convite não entra na lista.
- **Relações UML:** associação com os três atores.
- **Rastreabilidade:** `listaPresencaService.getByReuniao`;

# UC23 - Marcar presença

- **Objetivo:** gravar presente, ausente ou sem marcação para uma pessoa.
- **Atores:** Dono da reunião, Administrador e Administrador da comissão.
- **RF relacionado:** RF23. RNF10 e RNF11.
- **Gatilho:** toque em **Presente**, **Ausente** ou **Sem marcação**.
- **Entradas:** status; id da reunião; id da pessoa; sessão.
- **Pré-condições (deste caso):** a pessoa está na lista. Quem marca administra a reunião.
- **Fluxo principal:**
  1. `updateStatus` envia `PATCH /api/reunioes/:id/lista-presenca/:userId`.
  2. Presente ou ausente grava a marcação. Sem marcação apaga a marcação.
  3. O aviso mostra "Marcação de presença salva."
- **Fluxos alternativos e erros:** 404 "Participante não encontrado nesta reunião." 400 "Escolha presente, ausente ou sem marcação." A entrada e a saída já registradas não mudam.
- **Pós-condições (deste caso):** no máximo uma marcação por pessoa. O horário de entrada continua o do registro.
- **Relações UML:** associação com os três atores.
- **Rastreabilidade:** `listaPresencaService.updateMark`;

# UC24 - Registrar saída ou retorno

- **Objetivo:** anotar, na lista, que a pessoa saiu durante a reunião ou que voltou.
- **Atores:** Dono da reunião, Administrador e Administrador da comissão.
- **RF relacionado:** RF24. RNF10.
- **Gatilho:** toque em **Registrar saída** ou **Registrar retorno**.
- **Entradas:** horário `HH:mm`; motivo, só na saída; id da reunião; id da pessoa; sessão.
- **Pré-condições (deste caso):** a pessoa está presente, pela marcação ou pela entrada registrada. A reunião não está cancelada. O horário cabe no período da reunião.
- **Fluxo principal:**
  1. A saída pede o horário e o motivo opcional.
  2. `addEvent` envia `POST /api/reunioes/:id/lista-presenca/:userId/eventos`.
  3. O aviso mostra "Saída registrada na lista." ou "Retorno registrado na lista."
- **Fluxos alternativos e erros:** horário inválido responde 400 "Informe um horário válido (HH:mm)." Motivo acima de 500 caracteres responde 400 "O motivo deve ter no máximo 500 caracteres." Fora do período, 400 "O horário informado precisa estar dentro do período da reunião." Horário anterior ao último evento, 409 "O horário do novo evento precisa ser posterior ao evento anterior." Nova saída sem retorno, 409 "Registre o retorno antes de uma nova saída." Retorno sem saída, 409 "Registre uma saída antes do retorno." Sem presença, 409 "Marque a pessoa como presente antes de registrar a saída." Reunião cancelada, 409 "Não é possível registrar eventos em uma reunião cancelada."
- **Pós-condições (deste caso):** existe um evento `SAIDA` ou `RETORNO`, com quem registrou. O motivo só fica na saída.
- **Relações UML:** associação com os três atores.
- **Rastreabilidade:** `listaPresencaService.addEvent`;

# UC25 - Exportar a lista em PDF

- **Objetivo:** gerar o PDF da lista que está na tela e abrir o compartilhamento.
- **Atores:** Dono da reunião, Administrador e Administrador da comissão.
- **RF relacionado:** RF25.
- **Gatilho:** toque em **Exportar lista em PDF**.
- **Entradas:** a lista já carregada. Não há nova sessão na API.
- **Pré-condições (deste caso):** a lista foi consultada. O aparelho permite compartilhar arquivo.
- **Fluxo principal:**
  1. `handleExport` chama `exportListaPresencaPdf`.
  2. O app monta o HTML e gera o PDF no aparelho.
  3. O compartilhamento abre. Enquanto espera, o botão mostra "Preparando PDF...".
- **Fluxos alternativos e erros:** sem compartilhamento, "O compartilhamento não está disponível neste dispositivo." Falha ao montar o arquivo, "Não foi possível preparar o PDF."
- **Pós-condições (deste caso):** nenhuma gravação na API. O PDF fica no cache do aparelho até o compartilhamento.
- **Relações UML:** associação com os três atores.
- **Rastreabilidade:** `exportListaPresencaPdf`;
