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