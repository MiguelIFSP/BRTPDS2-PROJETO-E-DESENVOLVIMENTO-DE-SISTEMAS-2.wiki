## Descrição
Este requisito é realizado quando um novo usuário deseja realizar seu cadastro no sistema. O usuário deverá informar seus dados pessoais e as informações necessárias para criação da conta, e o sistema deverá validar e registrar os dados fornecidos.

## Entradas
O usuário deve informar os dados necessários para a criação de sua conta, como nome, e-mail, senha e demais informações exigidas pelo sistema.

## Origem
Este requisito é executado quando o usuário seleciona a opção de cadastro no sistema.

## Saída
Deve ser exibida uma mensagem informando que o cadastro foi realizado com sucesso.

## Destino
Os dados do usuário devem ser armazenados no sistema para permitir sua identificação e utilização dos recursos disponíveis.

## Ação
O sistema deve disponibilizar ao usuário a opção de realizar seu cadastro. Ao selecionar essa opção, o sistema deve apresentar os campos necessários para o cadastro. Após o preenchimento das informações, o usuário deve confirmar a operação. O sistema deve validar os dados informados, verificar a existência de cadastro com o mesmo e-mail ou identificador e, caso as informações estejam corretas, registrar o novo usuário.

## Pré-condição
O usuário não deve possuir um cadastro ativo no sistema com os mesmos dados de identificação.

## Pós-condição
O usuário deve estar cadastrado no sistema com seus dados armazenados corretamente.

## Efeitos colaterais
Caso os dados sejam inválidos, estejam incompletos ou já exista um cadastro com o mesmo identificador, o cadastro não deverá ser realizado e o sistema deverá informar o usuário sobre o problema.

## Diagrama de Sequência
Após o usuário selecionar a opção de cadastro, o sistema deve apresentar os campos necessários. O usuário deve preencher as informações e confirmar a operação. O sistema deve validar os dados, verificar a existência de cadastro e, caso estejam corretos, registrar o novo usuário no sistema.