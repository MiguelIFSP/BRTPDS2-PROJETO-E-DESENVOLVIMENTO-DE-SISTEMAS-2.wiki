```text
Incremento: 1
Escopo: RF17 a RF21
Responsável(eis): Cauê Watanabe de Campos
Fontes: sistema/api/src/services/votacaoService.ts; sistema/api/src/services/permissaoReuniaoService.ts; sistema/better-meet/src/components/VotacoesDaReuniao.tsx; sistema/better-meet/src/app/(tabs)/(reunioes)/votacao/[id].tsx; sistema/better-meet/src/app/(tabs)/(reunioes)/reuniao/[id].tsx
```

Este bloco é a votação de opções dentro da reunião. O dono da reunião cria a votação na página dela. O administrador da plataforma e o administrador da comissão também podem criar, encerrar e excluir. Quem está presente vota.

# Atores

| Ator | Tipo | Generalização | Responsabilidade | Evidência |
|---|---|---|---|---|
| Dono da reunião | Humano | Nenhuma | Cria, encerra e exclui a votação da reunião que criou. Vota se estiver presente | `criadoPorUserId`; `podeGerirReuniao` |
| Administrador | Humano | Nenhuma | Cria, encerra e exclui mesmo sem ser o dono. Só vota se participar e estiver presente | `Role.ADMIN` |
| Administrador da comissão | Humano | Nenhuma | Cria, encerra e exclui as votações das reuniões da comissão | papel `ADMINISTRADOR` |
| Participante | Humano | Nenhuma | Vê as votações. Vota se registrou a entrada e a reunião está em andamento | convite `ACEITO`; `presente` |

## Diagrama

<img width="378" height="384" alt="image" src="https://github.com/user-attachments/assets/200e17b3-c9e7-4f24-bf5d-103d4756e235" />


# UC17 - Consultar votações da reunião

- **Objetivo:** ver as votações da reunião e, ao abrir uma, as opções.
- **Atores:** Dono da reunião, Administrador, Administrador da comissão e Participante.
- **RF relacionado:** RF17. RNF09.
- **Gatilho:** a página da reunião ganha foco, ou o toque num card.
- **Entradas:** sessão; id da reunião; id da votação, no segundo passo.
- **Pré-condições (deste caso):** conta autenticada. A pessoa é dona, administra a reunião ou tem convite `ACEITO`.
- **Fluxo principal:**
  1. `VotacoesDaReuniao` chama `votacaoService.listByReuniao`.
  2. A API responde 200 com título, tipo, se está encerrada, total de votos e se a pessoa já votou.
  3. O toque no card chama `getById`.
  4. Os totais de cada opção só aparecem se a votação mostra resultado parcial ou se já encerrou. Na votação aberta, quem gere vê o nome de quem votou.
- **Fluxos alternativos e erros:** lista vazia mostra "Nenhuma votação nesta reunião." 403 "Você não pode ver esta reunião." 404 "Reunião não encontrada." ou "Votação não encontrada."
- **Pós-condições (deste caso):** nenhuma gravação.
- **Relações UML:** associação com os quatro atores.
- **Rastreabilidade:** `votacaoService.listByReuniao` e `votacaoService.getById`;

# UC18 - Criar votação

- **Objetivo:** gravar, na reunião, uma votação aberta ou secreta, com título e opções.
- **Atores:** Dono da reunião, Administrador e Administrador da comissão.
- **RF relacionado:** RF18.
- **Gatilho:** toque em **Nova votação** e depois em **Criar votação**.
- **Entradas:** título; tipo **Aberta** ou **Secreta**; de 2 a 6 opções; resultado parcial; troca de voto; id da reunião; sessão.
- **Pré-condições (deste caso):** `podeGerirReuniao`. Na tela, o botão some se a reunião está histórica. Na API, a reunião não pode estar encerrada nem cancelada.
- **Fluxo principal:**
  1. O painel **Nova votação** valida título, tipo e opções.
  2. O app envia `POST /api/reunioes/:id/votacoes`.
  3. A API grava a `Votacao` e as opções, com `encerrada` falso.
  4. O aviso mostra "Votação criada."
- **Fluxos alternativos e erros:** título ou opção inválida fica no campo e não chama a API. 403 "Você não pode criar uma votação nesta reunião." 409 "Esta reunião já terminou ou foi cancelada; não é possível criar votação."
- **Pós-condições (deste caso):** existe uma votação dessa reunião, com as opções na ordem digitada.
- **Relações UML:** associação com os três atores que gerem a reunião.
- **Rastreabilidade:** `votacaoService.create`;

# UC19 - Registrar voto

- **Objetivo:** gravar a opção escolhida, o voto nulo, ou trocar o voto quando a votação permite.
- **Atores:** Dono da reunião e Participante. O administrador só vota se também participar e estiver presente.
- **RF relacionado:** RF19. RNF08.
- **Gatilho:** toque numa opção, em **Voto nulo**, ou em **Trocar voto** e depois noutra opção.
- **Entradas:** `opcaoId` ou voto nulo; id da votação; sessão.
- **Pré-condições (deste caso):** a pessoa participa. Registrou a entrada e ainda não saiu. A reunião está em andamento. A votação não está encerrada.
- **Fluxo principal:**
  1. `VotacaoDetalheScreen.handleVote` envia `POST /api/votacoes/:id/voto`.
  2. A API grava um `VotacaoVoto`. Se a troca é permitida, o voto seguinte atualiza a mesma linha.
  3. As barras são atualizadas. A tela mostra "Registrando voto..." enquanto espera.
- **Fluxos alternativos e erros:** tocar de novo na própria escolha não chama a API. 403 "Só participantes da reunião podem votar." 409 "Registre sua entrada na reunião para votar." 409 "Você saiu da reunião e não pode mais votar." 409 "A votação só abre quando a reunião começa." 409 "Esta votação não permite alterar o voto." 410 "Esta votação já foi encerrada." 400 "Essa opção não pertence à votação."
- **Pós-condições (deste caso):** uma linha por pessoa. A troca, quando permitida, muda só `opcaoId`.
- **Relações UML:** associação com o Dono da reunião e com o Participante.
- **Rastreabilidade:** `votacaoService.vote`;

# UC20 - Encerrar votação

- **Objetivo:** impedir votos novos e trocas, mantendo o resultado.
- **Atores:** Dono da reunião, Administrador e Administrador da comissão.
- **RF relacionado:** RF20.
- **Gatilho:** toque em **Encerrar votação** e confirmação **Encerrar**.
- **Entradas:** id da votação; sessão. Sem corpo.
- **Pré-condições (deste caso):** quem encerra gere a reunião. O botão só aparece com `podeGerir` e votação aberta.
- **Fluxo principal:**
  1. O diálogo **Encerrar votação?** abre sem chamar a API.
  2. A confirmação envia `POST /api/votacoes/:id/encerrar`.
  3. A API grava `encerrada` verdadeiro. O aviso mostra "Votação encerrada."
- **Fluxos alternativos e erros:** cancelar o diálogo não chama a API. 403 "Você não pode encerrar esta votação."
- **Pós-condições (deste caso):** a votação está encerrada. Os votos permanecem. Um voto novo responde 410.
- **Relações UML:** associação com os três atores que gerem a reunião.
- **Rastreabilidade:** `votacaoService.close`;

# UC21 - Excluir votação

- **Objetivo:** apagar a votação e os votos.
- **Atores:** Dono da reunião, Administrador e Administrador da comissão.
- **RF relacionado:** RF21.
- **Gatilho:** toque em **Excluir votação** e confirmação **Excluir**.
- **Entradas:** id da votação; sessão. Sem corpo.
- **Pré-condições (deste caso):** quem exclui gere a reunião.
- **Fluxo principal:**
  1. O diálogo **Excluir votação?** abre sem chamar a API.
  2. A confirmação envia `DELETE /api/votacoes/:id`.
  3. A API apaga a `Votacao`. Opções e votos saem por `ON DELETE CASCADE`.
  4. A API responde 200 "Votação removida." e a tela volta para a reunião.
- **Fluxos alternativos e erros:** cancelar o diálogo não chama a API. 403 "Você não pode excluir esta votação." 404 "Votação não encontrada."
- **Pós-condições (deste caso):** não restam a votação, as opções nem os votos.
- **Relações UML:** associação com os três atores que gerem a reunião.
- **Rastreabilidade:** `votacaoService.delete`;
