# Descrição
Este caso de uso ocorre quando o presidente da comissão deseja convidar seus integrantes para participar de uma reunião, permitindo que cada convidado aceite ou recuse o convite. Também ocorre quando um integrante ou o presidente informa sua entrada ou saída da reunião, possibilitando o registro e o acompanhamento da participação dos membros.

Para maiores informações sobre os requisitos, consulte o  [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF02)  relacionados ao gerenciamento de reuniões, aos convites para os integrantes da comissão e ao controle de presença nas reuniões.

# Autores
Presidente da Comissão, Integrante da Comissão e Sistema de Gerenciamento de Reuniões.

# Pré-condição
Para enviar convites ou registrar entrada e saída, o usuário deve estar autenticado no sistema e possuir as permissões necessárias. A reunião deve estar cadastrada. Para registrar a saída, deve existir um registro de entrada válido do participante na reunião.

# Pós-condição
Os convites e as respostas dos integrantes ficam registrados no sistema, com a situação de cada convite identificada como pendente, aceito ou recusado. Os registros de entrada e saída armazenam as respectivas datas e horários, permitindo consultar o histórico de participação dos integrantes nas reuniões.

## Diagrama Geral de Casos de Uso

flowchart LR
    Presidente["Presidente da Comissão"]
    Integrante["Integrante da Comissão"]

    subgraph Sistema["Sistema de Gerenciamento de Reuniões"]
        Convite("Convidar membros da comissão")
        Responder("Aceitar ou recusar convite")
        Entrada("Informar entrada na reunião")
        Saida("Informar saída da reunião")
    end

    Presidente --> Convite
    Integrante --> Responder
    Presidente --> Entrada
    Integrante --> Entrada
    Presidente --> Saida
    Integrante --> Saida

    Convite -.-> Responder
