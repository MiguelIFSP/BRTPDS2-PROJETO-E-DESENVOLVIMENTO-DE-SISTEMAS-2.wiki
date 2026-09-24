## Descrição
Este requisito é realizado quando um usuário deseja solicitar acesso ao sistema. O usuário deverá informar os dados necessários para a solicitação, e o sistema deverá registrar o pedido para posterior análise e autorização do administrador.

## Entradas
O usuário deve informar os dados necessários para a solicitação de acesso ao sistema.

## Origem
Este requisito é executado quando o usuário deseja obter acesso ao sistema.

## Saída
Deve ser exibida uma mensagem informando que a solicitação de acesso foi realizada com sucesso.

## Destino
A solicitação deve ser armazenada no sistema para que possa ser analisada pelo administrador.

## Ação
O sistema deve disponibilizar ao usuário a opção de solicitar acesso. Ao selecionar essa opção, o sistema deve apresentar os campos necessários para a solicitação. Após o preenchimento das informações, o usuário deve confirmar a solicitação. O sistema deve validar os dados informados e, caso estejam corretos, registrar a solicitação para posterior análise e autorização ou rejeição pelo administrador.

## Pré-condição
O usuário deve possuir acesso à tela de solicitação de acesso e não possuir uma solicitação pendente para o mesmo sistema ou organização.

## Pós-condição
A solicitação de acesso deve estar registrada no sistema, aguardando a análise do administrador.

## Efeitos colaterais
Caso os dados informados sejam inválidos ou estejam incompletos, a solicitação não deverá ser registrada e o sistema deverá informar o usuário sobre os erros encontrados.

## Diagrama de Sequência
Após o usuário selecionar a opção de solicitar acesso, o sistema deve apresentar os campos necessários. O usuário deve informar os dados solicitados e confirmar a operação. O sistema deve validar as informações e, caso estejam corretas, registrar a solicitação no sistema.