Os casos de uso descrevem o comportamento básico do sistema.

# Cadastro de usuário
O usuário realiza seu cadastro no sistema, podendo posteriormente solicitar acesso e gerenciar seus próprios dados.
Para mais detalhes, consulte os diagramas de caso de uso no [detalhamento deste tópico](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/DCU-%E2%80%90-Cadastro-de-usu%C3%A1rio).

# Cadastro de organizações
O usuário solicita a criação de uma organização, o administrador autoriza/revoga e pode gerenciar as organizações criadas.
Para mais detalhes, diagramas de caso de uso no [detalhamento deste tópico](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Cadastro-de-organiza%C3%A7%C3%B5es).

# Troca de senha de usuário

O usuário autenticado pode alterar sua própria senha, informando a senha atual e uma nova senha, que será validada e armazenada de forma segura.

Para mais detalhes, consulte os diagramas de caso de uso no [detalhamento deste tópico](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Troca-de-senha-de-usu%C3%A1rio).

# Recuperação de conta

O usuário que perdeu o acesso à sua conta pode solicitar a recuperação informando o e-mail cadastrado e utilizar um token temporário para redefinir sua senha.

Para mais detalhes, consulte os diagramas de caso de uso no [detalhamento deste tópico](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Recupera%C3%A7%C3%A3o-de-conta).

# Alteração de dados pessoais

O usuário autenticado pode alterar seus próprios dados pessoais, como nome e e-mail, após a validação das informações fornecidas pelo sistema.

Para mais detalhes, consulte os diagramas de caso de uso no [detalhamento deste tópico](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Altera%C3%A7%C3%A3o-de-dados-pessoais).

# Tema preferido do aplicativo

O usuário autenticado pode selecionar o tema visual de sua preferência, escolhendo entre tema claro, escuro ou seguindo o sistema, com a preferência sendo armazenada para futuras sessões.

Para mais detalhes, consulte os diagramas de caso de uso no [detalhamento deste tópico](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Tema-preferido-do-aplicativo).

# Comissões

O Módulo de Comissões que permite a estruturação de grupos de trabalho dentro do BetterMeet.

Para mais detalhes, consulte os diagramas de caso de uso no [detalhamento deste tópico](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-uso:-comissao).

# Status do sistema e dos subsistemas

O usuário autenticado consulta o status atual e o histórico dos subsistemas, que são verificados automaticamente a cada 3 horas e podem reportar o próprio status.

Para mais detalhes, consulte os diagramas de caso de uso no [detalhamento deste tópico](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Status-do-sistema-e-dos-subsistemas).

# Relatórios do sistema

O usuário autenticado visualiza indicadores de organizações e comissões, e o administrador também visualiza os relatórios globais e o de usuários, podendo promover ou rebaixar outros usuários a partir da listagem.

Para mais detalhes, consulte os diagramas de caso de uso no [detalhamento deste tópico](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Relat%C3%B3rios-do-sistema).

# Reinicialização de subsistemas

O administrador inicia, para ou reinicia os subsistemas pelo painel de gestão ou pelo app mobile, sem acessar o servidor.

Para mais detalhes, consulte os diagramas de caso de uso no [detalhamento deste tópico](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Reinicializa%C3%A7%C3%A3o-de-subsistemas).

# Setup inicial e inicialização do sistema

O administrador do servidor prepara e inicia todos os subsistemas de uma só vez com o script de setup.

Para mais detalhes, consulte os diagramas de caso de uso no [detalhamento deste tópico](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Setup-inicial-e-inicializa%C3%A7%C3%A3o-do-sistema).

# Reset do sistema

O administrador do servidor encerra os subsistemas e, se desejado, apaga os dados do sistema, podendo fazer backup dos volumes antes.

Para mais detalhes, consulte os diagramas de caso de uso no [detalhamento deste tópico](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Reset-do-sistema).

# Participação em reuniões da comissão

O sistema permite que o presidente convide os membros da comissão para participar de reuniões, possibilitando que os convidados aceitem ou recusem os convites. Além disso, os integrantes e o presidente podem registrar sua entrada e saída das reuniões, permitindo o controle e o acompanhamento da participação dos membros.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Participação-em-reuniões-da-comissão).

# Redigir ata

O administrador ou o secretário da comissão redige e edita a ata da reunião, com formatação textual, parágrafos e tabelas, e a salva, disponibilizando-a para votação.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Redigir-ata).

# Consultar ata

Os integrantes da comissão com registro de entrada leem a ata salva; facilitador e membro a veem sem controles de edição.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Consultar-ata).

# Votar na ata

Os integrantes da comissão aprovam ou reprovam a ata salva, com um voto por integrante e possibilidade de troca.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Votar-na-ata).

# Exportar ata

Qualquer integrante com acesso à leitura exporta a ata salva em PDF, para salvar ou compartilhar.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Exportar-ata).

# Consultar votações da reunião

O administrador ou o usuário comum com vínculo à reunião vê as votações da reunião e, ao abrir uma, as opções e as contagens.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Consultar-vota%C3%A7%C3%B5es-da-reuni%C3%A3o).

# Criar votação

Quem pode gerir a reunião cria uma votação aberta, com título e de duas a seis opções.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Criar-vota%C3%A7%C3%A3o).

# Registrar voto

O participante da reunião grava a opção escolhida ou substitui a escolha anterior, enquanto a votação estiver aberta.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Registrar-voto).

# Encerrar votação

Quem pode gerir a reunião encerra a votação, impedindo novos votos e trocas e mantendo o resultado.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Encerrar-vota%C3%A7%C3%A3o).

# Excluir votação

Quem pode gerir a reunião exclui a votação, suas opções e seus votos.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Excluir-vota%C3%A7%C3%A3o).

# Consultar histórico de reuniões

O usuário vê as reuniões em que sua presença foi registrada, da mais recente para a mais antiga.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Consultar-hist%C3%B3rico-de-reuni%C3%B5es).

# Registrar entrada na reunião

O membro da comissão registra sua presença na reunião, gravando o horário de entrada.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Registrar-entrada-na-reuni%C3%A3o).

# Registrar saída da reunião

O membro da comissão fecha sua presença, gravando o horário de saída sem perder a entrada.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Registrar-sa%C3%ADda-da-reuni%C3%A3o).

# Acessar e baixar o manual

O usuário encontra e obtém o manual de utilização do Better Meet em PDF, pelo aviso de primeiro acesso ou pela seção Ajuda.

Para mais detalhes, consulte o [detalhamento deste caso de uso](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Caso-de-Uso:-Acessar-e-baixar-o-manual).
