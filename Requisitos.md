# Requisitos Funcionais
Descrevem funcionalidades do sistema.

## RF01 - Cadastro de usuário
Este requisito é realizado quando o usuário deseja realizar seu cadastro no sistema. O sistema deve permitir que o usuário informe seus dados, valide as informações fornecidas e registre seu cadastro, possibilitando posteriormente o acesso e gerenciamento de seus dados. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF01)

## RF02 - Cadastro de organizações
Este requisito é realizado quando o usuário deseja solicitar a criação de uma nova organização ou quando o administrador deseja gerenciar as organizações cadastradas no sistema. O sistema deve permitir que o usuário solicite a criação de uma organização e que o administrador possa analisar, autorizar, revogar e gerenciar as organizações existentes. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF02)

## RF03 - Troca de senha de usuário
Este requisito é realizado quando o usuário autenticado deseja alterar sua própria senha no sistema. O sistema deve permitir que o usuário informe a senha atual e uma nova senha, validando as informações e armazenando o novo hash da senha. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF03)

## RF04 - Recuperação de conta
Este requisito é realizado quando o usuário perde o acesso à sua conta e deseja redefinir sua senha. O sistema deve permitir que o usuário informe o e-mail cadastrado, gere um token temporário e possibilite a definição de uma nova senha após a validação do token. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF04)

## RF05 - Alteração de dados pessoais
Este requisito é realizado quando o usuário autenticado deseja alterar seus dados pessoais, como nome e e-mail. O sistema deve validar as informações fornecidas, verificar a disponibilidade do novo e-mail e atualizar os dados do usuário. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF05)

## RF06 - Tema preferido do aplicativo
Este requisito é realizado quando o usuário autenticado deseja alterar o tema visual do aplicativo. O sistema deve permitir a escolha entre os temas claro, escuro ou seguir o sistema operacional, aplicando a alteração imediatamente e armazenando a preferência para futuras sessões. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF06)

## RF07 - Cadastro e Gestão de Comissões
Este requisito é realizado quando um membro de uma organização aprovada deseja criar uma nova comissão de trabalho ou visualizar e excluir comissões existentes. O sistema deve permitir informar o nome e a descrição, definir o criador automaticamente como Administrador, listar as comissões da organização e permitir a exclusão restrita ao Administrador.

## RF08 - Gestão de Equipa e Papéis na Comissão
Este requisito é realizado quando um Administrador ou Facilitador de uma comissão deseja gerenciar os participantes. O sistema deve permitir adicionar novos membros da organização atribuindo papéis específicos (`ADMINISTRADOR`, `FACILITADOR`, `SECRETARIO`, `MEMBRO`) e remover membros respeitando as travas de segurança (impedindo a remoção do último administrador ou ações indevidas por facilitadores).

## RF09 - Status do sistema e dos subsistemas
Este requisito é realizado quando um usuário autenticado deseja consultar o status atual e o histórico dos subsistemas, e automaticamente, quando o sistema verifica a saúde de cada subsistema a cada 3 horas. O sistema deve registrar cada checagem, permitir que os demais sistemas reportem o próprio status e exibir essas informações no aplicativo e no painel de gestão. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF09)

## RF10 - Relatórios de usuários, organizações e comissões
Este requisito é realizado quando o usuário autenticado deseja visualizar indicadores sobre organizações, comissões e usuários. O sistema deve calcular os relatórios a partir dos dados atuais, exibindo ao administrador os relatórios globais e o de usuários, e ao usuário comum apenas os das organizações e comissões das quais participa. A partir da listagem de usuários, o administrador pode promover ou rebaixar outros usuários, sem deixar a plataforma sem administrador. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF10)

## RF11 - Reinicialização de subsistemas
Este requisito é realizado quando o administrador deseja iniciar, parar ou reiniciar um subsistema pelo painel de gestão ou pelo app mobile, sem acessar o servidor. O sistema deve validar o administrador, executar a ação no PM2 ou no Docker apenas para subsistemas conhecidos e atualizar o status exibido no painel. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF11)

## RF12 - Setup inicial e inicialização do sistema
Este requisito é realizado quando o administrador do servidor deseja preparar e iniciar todos os subsistemas de uma só vez. O sistema deve fornecer um script que instala as dependências, configura os arquivos de ambiente, sobe os bancos e as APIs, cria o administrador padrão, registra o status inicial e disponibiliza o painel de gestão. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF12)

## RF13 - Reset do sistema
Este requisito é realizado quando o administrador do servidor deseja encerrar todos os subsistemas e, se desejado, apagar os dados do sistema. Os subsistemas devem ser encerrados pelo PM2 ou pelo painel de gestão e, para o reset completo, os containers e volumes do Docker devem ser removidos, com a possibilidade de backup prévio dos volumes. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF13)

## RF14 - Participação em reuniões da comissão
Este requisito é realizado quando o presidente da comissão deseja convidar seus integrantes para participar de uma reunião, permitindo que cada convidado aceite ou recuse o convite. O sistema deve permitir o gerenciamento dos convites, o registro das respostas dos integrantes e o controle de presença por meio dos registros de entrada e saída dos participantes, armazenando o histórico de participação para consulta posterior. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF14)

## RF15 - Geração e gerenciamento de lista de presença
Este requisito é realizado quando o usuário deseja visualizar, revisar e compartilhar a lista de presença de uma reunião. O sistema deve permitir a consolidação das informações dos participantes, incluindo dados de identificação, horários de entrada e saída, tempo de permanência e status de participação. Deve também permitir a visualização da lista, a realização de marcações e observações individuais, o salvamento de revisões em novas versões, a consulta ao histórico de versões e o compartilhamento ou exportação da lista nos formatos disponíveis.[(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF15)

## RF16 - Ata de reunião
Este requisito é realizado quando um integrante da comissão que registrou entrada em uma reunião deseja redigir, consultar, votar ou exportar a ata dessa reunião. O sistema deve permitir que o administrador e o secretário da comissão redijam e editem a ata com formatação textual, parágrafos e tabelas, e que os quatro cargos da comissão leiam a ata salva, aprovem ou reprovem o texto, com um voto por integrante e possibilidade de troca, e a exportem em PDF, sanitizando o conteúdo, detectando edições concorrentes e invalidando os votos quando o texto for alterado. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF16)

## RF17 - Votar em opções de uma reunião
Este requisito é realizado quando o usuário deseja criar uma votação com opções dentro de uma reunião ou participar de uma votação existente. O sistema deve permitir que o administrador do sistema ou o criador da reunião crie a votação com título e de duas a seis opções, a encerre ou a exclua e veja quem votou em cada opção, e que quem participa da reunião vote em uma das opções, com um voto por pessoa e possibilidade de troca enquanto a votação estiver aberta, acompanhando o resultado em barras. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF17)

## RF18 - Consultar o histórico de reuniões e registrar presença
Este requisito é realizado quando o usuário deseja ver as reuniões em que sua presença foi registrada e quando o membro da comissão deseja registrar sua entrada e sua saída em uma reunião. O sistema deve exibir, da mais recente para a mais antiga, as reuniões em que a presença do usuário foi registrada e permitir que o membro da comissão registre a entrada e a saída na página da reunião, mantendo um único registro de presença por pessoa e reunião. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF18)

## RF19 - Disponibilizar o manual de utilização
Este requisito é realizado quando o usuário deseja conhecer o funcionamento do sistema ou obter o manual de utilização do Better Meet. O sistema deve apresentar, no primeiro acesso após o cadastro, um aviso perguntando se o usuário deseja conhecer o sistema, e disponibilizar o manual em formato PDF para acesso e download pela seção de ajuda, informando o resultado da operação. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF19)

---

# Requisitos Não Funcionais
Descrevem propriedades do sistema.

## RNF01 - Tecnologias e Frameworks
O aplicativo mobile deve ser construído com React Native e Expo, gerenciando seu estado com Zustand. O backend deve ser desenvolvido em Node.js com Express e ORM Prisma (7.10).

## RNF02 - Proteção de Dados Sensíveis
Nenhuma informação sensível de usuário ou do sistema deve ser exposta de forma indevida no aplicativo móvel para usuário o qual não tenha uma finalidade justa para acessar essas informações.

## RNF03 - Tecnologia Backend 
A API REST deve ser construída em Node.js com Express, utilizando Prisma ORM para comunicação com o banco de dados MySQL.

## RNF04 - Velocidade de Carregamento
A tela inicial deve aparecer em, no máximo, 15 segundos após o login/autenticação.

## RNF05 - Documentação da API
As rotas do backend devem ser documentadas utilizando Swagger/OpenAPI, apresentando parâmetros, exemplos de resposta e códigos de erro.

## RNF06 - Criptografia de senha
As senhas devem ser criptografadas em hash-256.

## RNF07 - Interface gráfica
RNF – Painel Administrativo:
O painel administrativo deverá permitir o gerenciamento do sistema por meio de uma interface gráfica, sem a necessidade de utilização de comandos diretamente no terminal do servidor.

## RNF08 - Segurança no cadastro de organização
Os dados informados durante o cadastro de uma organização devem ser protegidos, permitindo o acesso e a alteração dessas informações somente a usuários autorizados.

## RNF09 - Confirmação da solicitação de organização
Após o cadastro de uma organização ser realizado com sucesso, o sistema deve apresentar uma seção informando ao usuário que a solicitação foi registrada e está pendente.

## RNF10 - Validação dos dados do cadastro
O sistema deve validar os dados informados pelo usuário durante o cadastro, impedindo o registro de informações em formato inválido ou campos obrigatórios não preenchidos.

## RNF11 - Facilidade de cadastro
O processo de cadastro deve apresentar os campos e orientações necessárias de forma clara, permitindo que o usuário compreenda facilmente as informações que devem ser preenchidas.

## RNF12 - Autenticação Segura por Token JWT no Módulo de Comissões
Todas as requisições de criação, listagem, exclusão e gestão de membros de comissões devem validar obrigatoriamente o token de autenticação JWT via cabeçalho HTTP (`Authorization: Bearer`), garantindo que o utilizador autenticado tenha permissões válidas antes de executar qualquer alteração no banco de dados.

## RNF13 - Periodicidade das checagens automáticas
O sistema deve verificar a saúde dos subsistemas a cada 3 horas (00h, 03h, 06h, 09h, 12h, 15h, 18h, 21h), sem intervenção manual

## RNF14 - Isolamento de falhas entre checagens
A falha em checar um subsistema não pode impedir a checagem dos demais (checagens executadas em paralelo, cada uma com seu próprio tratamento de erro)

## RNF15 - Timeout de checagens externas
Toda chamada de rede a um subsistema externo deve ter timeout de 5 segundos, para não travar o ciclo do cron indefinidamente

## RNF16 - Autenticação diferenciada por tipo de acesso
Rotas de leitura (consulta de status) exigem token JWT de usuário autenticado; rotas de escrita (registrar/forçar checagem) exigem chave de API própria para comunicação entre serviços

## RNF17 - Comparação seguro de credenciais
A validação da chave de API deve ser feita em tempo constante (`crypto.timingSafeEqual`), para não expor a chave a ataques de timing

## RNF18 - Isolamento de infraestrutura
O banco de dados de monitoramento deve rodar em um container/instância separada do banco da aplicação, para que uma falha no banco da aplicação não derrube também o monitoramento

## RNF19 - Retenção histórica
Registros de status (`StatusCheck`) não são sobrescritos nem apagados automaticamente — cada checagem gera um novo registro, preservando o histórico completo para cálculo de uptime e auditoria

## RNF20 - Tecnologia
API REST implementada em Node.js + TypeScript + Express, com Prisma ORM sobre MySQL 8.4, containerizado via Docker

## RNF21 - Whitelist fixa de subsistemas controláveis
Nenhum nome vindo do `body`/`params` pode virar comando arbitrário pro PM2 ou Docker — só os nomes conhecidos (`api`, `monitoring`, `management`, `database`, `monitoring-database`) são aceitos

## RNF22 - Autorização por papel
Toda ação de start/stop/restart exige token JWT válido **e** `role: ADMIN`; um usuário comum autenticado recebe `403` mesmo com token válido. **Limitação conhecida**: a API de Gestão lê o `role` do próprio token, então um administrador rebaixado continua podendo agir sobre os subsistemas até o token vencer (7 dias) ou até fazer login de novo

## RNF23 - Resposta antes de efeito colateral irreversível
Ao agir sobre si mesma, a API de Gestão responde `202` antes de disparar o comando de restart/stop, evitando deixar a conexão HTTP pendente indefinidamente

## RNF24 - Ausência de banco de dados próprio
A API de Gestão não mantém estado persistente próprio (sem schema/tabelas); autenticação é validada via JWT compartilhado com a Data API, e status é delegado à API de Monitoramento — reduz pontos únicos de falha adicionais

## RNF25 - Portabilidade do acesso ao Docker
A conexão com o Docker Engine detecta automaticamente o sistema operacional (named pipe no Windows, socket Unix no Linux), sem configuração manual

## RNF26 - Tecnologia
API REST em Node.js + TypeScript + Express; comunicação com PM2 via API programática (pacote `pm2`) e com Docker via `dockerode`; painel administrativo em React Native Web (Expo), servido como build estático pela própria API de Gestão em `/admin`. As mesmas ações também ficam disponíveis no app mobile para administradores

## RNF27 - Setup idempotente
O script de setup (`start-all.ps1`) deve poder ser executado repetidas vezes sem duplicar containers, sem sobrescrever segredos já válidos nos `.env` e sem alterar o banco quando não houver migration pendente (API de dados) ou quando o schema já estiver em sincronia (monitoramento)

## RNF28 - Segredos compartilhados consistentes
`JWT_SECRET` e a chave de API interna devem ter um único valor, gerado aleatoriamente (32 bytes) e replicado em todos os projetos que os usam — nunca um valor diferente por arquivo

## RNF29 - Reset destrutivo apenas manual
Não deve existir endpoint ou botão que apague os dados do sistema; o reset completo exige acesso ao servidor e a remoção explícita dos volumes (`docker compose down -v`), evitando perda de dados por acidente ou por um token comprometido

## RNF30 - Persistência e backup via volumes
Os dados dos dois bancos devem ficar em volumes Docker nomeados (`db_better_meet_data`, `db_monitoring_better_meet_data`), independentes do ciclo de vida dos containers, permitindo recriar containers sem perda de dados e fazer backup/restauração copiando o conteúdo dos volumes

## RNF31 - Escopo do relatório conforme o papel
Administradores veem relatórios globais; usuários comuns veem apenas dados das organizações e comissões das quais participam. As rotas globais exigem `role: ADMIN` no servidor (`403` caso contrário), independentemente do que o app exibe

## RNF32 - Proteção de dados pessoais no relatório de usuários
O relatório de usuários expõe dados de outras pessoas (nome, e-mail, vínculos) e deve ser acessível somente por administradores, tanto na interface (aba oculta) quanto na API (`requireAdmin`)

## RNF33 - Relatórios calculados sob demanda
Os relatórios devem ser calculados a partir dos dados atuais a cada requisição, sem tabelas de agregação ou cache, garantindo que reflitam imediatamente mudanças como aprovação de organizações ou alteração de equipe

## RNF34 - Isolamento de falhas entre relatórios
A falha no carregamento de um relatório não pode impedir a exibição dos demais — cada aba carrega de forma independente e mostra seu próprio erro

## RNF35 - Série temporal completa
O crescimento mensal deve sempre apresentar os últimos 12 meses, incluindo meses sem registros (valor 0), para que os gráficos não tenham lacunas. O mês de cada registro é o de Brasília (`America/Sao_Paulo`)

## RNF36 - Controle de acesso às reuniões
O sistema deve permitir o gerenciamento de convites e o registro de presença somente a usuários autenticados e autorizados.

## RNF37 - Integridade dos registros de participação
O sistema deve impedir convites duplicados, registros de entrada repetidos e saídas sem uma entrada válida.

## RNF38 - Dias no fuso do negócio
Os horários são gravados em UTC, mas todo agrupamento por dia do monitoramento (relatório diário e histórico) deve usar o fuso `America/Sao_Paulo`, independentemente do fuso da máquina onde a API roda, para que uma checagem feita à noite não apareça no dia seguinte.

## RNF39 - Perfil lido do banco a cada requisição
Na Data API, o token comprova quem é a pessoa, mas o perfil (`role`) é lido do banco a cada requisição. Assim, promoção e rebaixamento valem na próxima requisição (sem esperar o token de 7 dias vencer), e o token de uma conta excluída deixa de valer (`401`).

## RNF40 - Plataforma sempre com administrador
Ninguém altera o próprio perfil (`403`), e o último administrador não pode ser rebaixado (`409`). A contagem de administradores e a gravação ficam na mesma transação, para que dois rebaixamentos simultâneos não deixem a plataforma sem administrador.

## RNF41 - Confirmação de ações de perfil
Promover ou rebaixar um usuário exige confirmação explícita, com a explicação do que a pessoa ganha ou perde de acesso.

## RNF42 - Compatibilidade entre dispositivos
O módulo de lista de presença deve funcionar corretamente nos sistemas Android e iOS, mantendo o mesmo comportamento e a consistência das informações apresentadas ao usuário.

## RNF43 - Identificação dos participantes
O sistema deve apresentar os participantes da lista de presença por meio de seus nomes e endereços de e-mail, permitindo sua identificação e seleção sem exigir que o usuário conheça ou informe IDs internos.

## RNF44 - [A CONFIRMAR] Conteúdo da ata de reunião
O conteúdo da ata é um fragmento HTML sanitizado pela API, com limite de 50.000 caracteres de entrada, que exige texto visível após a sanitização e mantém apenas os elementos e atributos de formatação permitidos, sem scripts, imagens, eventos, CSS arbitrário ou conteúdo externo. [A CONFIRMAR: o título e a redação deste requisito não constam nas fontes; este texto foi derivado do dicionário de dados da ata, que o relaciona a `Reuniao.conteudoAta`.] [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF16)

## RNF45 - [A CONFIRMAR] Versão e votos da ata
A versão da ata é incrementada a cada alteração efetiva do texto, a edição e o voto sobre uma versão antiga são recusados (409) e cada integrante tem no máximo um voto por reunião, removido quando o texto muda, com a escrita condicional serializando edição e voto. [A CONFIRMAR: o título e a redação deste requisito não constam nas fontes; este texto foi derivado do dicionário de dados da ata, que o relaciona a `Reuniao.versaoAta` e `AtaVoto`.] [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF16)

## RNF46 - Um voto por pessoa em cada votação
A mesma pessoa não pode ter duas linhas de voto na mesma votação, garantido por chave única sobre a votação e o usuário. A troca de opção atualiza a linha existente. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF17)

## RNF47 - Uma presença por pessoa em cada reunião, com horário do servidor
A mesma pessoa não pode ter duas linhas de presença na mesma reunião. O cliente não controla quem registra nem os horários: a identidade vem do token, o horário de entrada vem do banco e o de saída vem do servidor, e requisições simultâneas resultam em uma só linha. Repetir a saída não altera o horário já gravado. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF18)

## RNF48 - Autenticação obrigatória e sessão revalidada em cada requisição
As rotas do histórico de reuniões e do registro de entrada e saída só executam consultas de negócio com um token válido, de conta que ainda existe, e o perfil do usuário é lido do banco a cada requisição. Requisições sem token, com token inválido ou expirado, com dados incompletos ou de conta excluída recebem 401, e identificadores inválidos recebem 400, antes de qualquer consulta. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF18)

## RNF49 - Compatibilidade do manual
O manual deve poder ser baixado ou salvo nas plataformas suportadas pelo sistema (Web, Android e iOS), mantendo o formato PDF e o nome de arquivo identificável `Manual-do-Usuario-Better-Meet.pdf`. O sistema deve informar claramente se a operação foi concluída ou se ocorreu algum erro, sem indicar sucesso em caso de falha. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF19)

## RNF50 - Compatibilidade com o Expo SDK 58
Os pacotes do SDK do Expo declarados no aplicativo mobile e no painel web de gestão devem estar nas versões exigidas pelo SDK 58, incluindo o framework (expo, react-native, react e expo-router), sem divergência de versão apontada pelo `expo-doctor`. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Manutencao-Migracao-Expo-58)

## RNF51 - Qualidade estática do código migrado
O código TypeScript do aplicativo mobile e do painel web deve compilar com o compilador TypeScript e passar no ESLint do Expo do SDK 58, sem erros nem avisos. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Manutencao-Migracao-Expo-58)

## RNF52 - Ausência de regressão nos testes automatizados
Todos os testes automatizados existentes do aplicativo mobile devem passar sobre o SDK 58, sem que nenhum teste tenha sido removido ou ignorado para isso. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Manutencao-Migracao-Expo-58)

## RNF53 - Execução em Android e iOS
O aplicativo mobile deve iniciar, autenticar e navegar nas quatro abas, em um dispositivo Android e em um dispositivo iOS, sobre o SDK 58, com o mesmo comportamento anterior à migração, e o painel web deve abrir e permitir o login do administrador. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Manutencao-Migracao-Expo-58)

## RNF54 - Ambiente de execução (Node)
A versão do Node usada no desenvolvimento e na construção dos aplicativos Expo deve atender ao campo `engines` do react-native 0.88.1: `^22.13.0 || ^24.3.0 || >= 26.0.0`. [(ver mais detalhes)](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/Manutencao-Migracao-Expo-58)
