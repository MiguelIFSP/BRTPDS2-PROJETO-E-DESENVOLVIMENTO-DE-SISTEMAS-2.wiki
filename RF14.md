
# Participação em reuniões da comissão

## Descrição
Este requisito é realizado quando o presidente da comissão deseja convidar seus integrantes para participar de uma reunião, permitindo que cada convidado aceite ou recuse o convite. Também contempla o registro de entrada e saída dos integrantes e do presidente durante a reunião, possibilitando o controle de presença e o armazenamento do histórico de participação.

## Entradas
O presidente deve acessar uma reunião cadastrada, selecionar os integrantes que deseja convidar e confirmar o envio dos convites. O integrante deve acessar o convite recebido e informar se aceita ou recusa a participação. Durante a reunião, o integrante ou o presidente deve solicitar o registro de sua entrada e, posteriormente, de sua saída.

## Origem
As solicitações são realizadas por meio da interface do BetterMeet. O presidente é responsável por enviar os convites, enquanto os integrantes podem responder aos convites recebidos. Os participantes utilizam a interface do sistema para registrar sua entrada e saída da reunião.

## Saída
O sistema deve confirmar o envio dos convites e registrar a resposta de cada integrante. As respostas devem ser identificadas como pendentes, aceitas ou recusadas. Para o controle de presença, o sistema deve confirmar os registros de entrada e saída, armazenando as respectivas datas e horários.

## Destino
Os dados dos convites, das respostas e dos registros de presença devem ser armazenados no banco de dados do BetterMeet, associados à reunião, à comissão e aos respectivos participantes. Essas informações devem estar disponíveis para consulta posterior, conforme as permissões de acesso.

## Ação
**1. Enviar convites.** O presidente deve acessar uma reunião cadastrada, selecionar os integrantes da comissão e confirmar o envio. O sistema deve registrar os convites com o estado inicial pendente e disponibilizá-los aos integrantes selecionados.

**2. Aceitar ou recusar convites.** O integrante deve acessar o convite recebido e selecionar a opção de aceitar ou recusar. O sistema deve registrar a resposta e atualizar a situação do convite. O presidente deve poder consultar as respostas dos integrantes convidados.

**3. Registrar entrada na reunião.** O integrante ou o presidente deve acessar a reunião e selecionar a opção para informar sua entrada. O sistema deve verificar se o participante está autorizado e se já existe um registro de entrada válido. Caso a operação seja permitida, deve registrar a data e o horário da entrada e confirmar a operação.

**4. Registrar saída da reunião.** O integrante ou o presidente deve acessar a reunião e selecionar a opção para informar sua saída. O sistema deve verificar se existe um registro de entrada válido e se a saída ainda não foi registrada. Caso as condições sejam atendidas, deve registrar a data e o horário da saída e confirmar a operação.

**5. Consultar convites e presença.** O presidente deve poder consultar a situação dos convites e os registros de entrada e saída dos participantes, permitindo acompanhar a participação dos integrantes na reunião.

## Pré-condição
O usuário deve estar autenticado no sistema e possuir autorização para realizar a operação solicitada. A reunião deve estar cadastrada e associada à comissão correspondente. Para enviar convites, o usuário deve possuir permissão para gerenciar a reunião. Para responder a um convite, o integrante deve ter sido convidado. Para registrar a saída, deve existir um registro de entrada válido do participante na reunião.

## Pós-condição
Os convites e as respostas dos integrantes ficam registrados no sistema. Os registros de entrada e saída são associados aos respectivos participantes e à reunião, contendo as datas e os horários das operações. O presidente pode consultar a situação dos convites e acompanhar os registros de presença dos integrantes.

## Efeitos colaterais
Caso um integrante recuse o convite, a resposta deve permanecer registrada e disponível para consulta pelo presidente. Caso o participante tente registrar a entrada ou a saída mais de uma vez, o sistema deve verificar os registros existentes e impedir duplicidades indevidas. Não deve ser permitido registrar uma saída sem uma entrada válida. Caso ocorra uma falha no envio do convite ou no armazenamento de um registro de presença, o sistema deve informar que a operação não foi concluída.

## Diagrama de Sequência

```mermaid
sequenceDiagram
    actor P as Presidente da Comissão
    actor I as Integrante da Comissão
    participant S as Sistema BetterMeet
    participant DB as Banco de Dados

    alt Envio de convite
        P->>S: Selecionar reunião e integrantes
        S->>DB: Consultar reunião e integrantes
        DB-->>S: Retornar dados da reunião
        S-->>P: Exibir integrantes disponíveis
        P->>S: Confirmar envio dos convites
        S->>DB: Registrar convites pendentes
        DB-->>S: Confirmar registro
        S-->>I: Disponibilizar convite
    else Resposta ao convite
        I->>S: Aceitar ou recusar convite
        S->>DB: Consultar convite
        DB-->>S: Retornar dados do convite
        S->>DB: Atualizar resposta do convite
        DB-->>S: Confirmar atualização
        S-->>I: Informar resultado da operação
        S-->>P: Disponibilizar situação do convite
    else Registro de entrada
        I->>S: Solicitar registro de entrada
        S->>DB: Consultar presença do participante
        DB-->>S: Retornar situação da presença
        alt Entrada ainda não registrada e participante autorizado
            S->>DB: Registrar data e horário de entrada
            DB-->>S: Confirmar registro
            S-->>I: Entrada registrada
        else Entrada já registrada ou participante não autorizado
            S-->>I: Informar impossibilidade de registrar entrada
        end
    else Registro de saída
        I->>S: Solicitar registro de saída
        S->>DB: Consultar entrada e saída do participante
        DB-->>S: Retornar situação da presença
        alt Entrada válida e saída ainda não registrada
            S->>DB: Registrar data e horário de saída
            DB-->>S: Confirmar registro
            S-->>I: Saída registrada
        else Entrada inexistente ou saída já registrada
            S-->>I: Informar impossibilidade de registrar saída
        end
    end
```