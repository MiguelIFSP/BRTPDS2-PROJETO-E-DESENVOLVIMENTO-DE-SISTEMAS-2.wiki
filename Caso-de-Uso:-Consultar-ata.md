# Consultar ata

## Descrição

Este caso de uso ocorre quando um integrante da comissão, depois de registrar a entrada na reunião, abre a opção Ata de reunião para ler a ata salva. Facilitador e membro veem o texto sem controles de edição e, enquanto não houver ata, uma mensagem de espera. A tela exibe os totais de aprovações e reprovações e o voto do próprio usuário, sem divulgar os votos individuais de terceiros. No celular, a leitura usa WebView sem JavaScript, com política de segurança de conteúdo e bloqueio de navegação externa; na web, o conteúdo é sanitizado de novo na leitura, e o conteúdo legado também é sanitizado. Registrar a saída da reunião não revoga o acesso.

Identificador deste caso de uso nos documentos do incremento: UC18.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF16) relacionado à ata de reunião.

## Atores

Administrador, Secretário, Facilitador e Membro da comissão (com registro de entrada na reunião)

## Pré-condição

O usuário deve estar autenticado, ter vínculo atual com a comissão e ter registrado entrada na reunião. Um convite aceito sem registro de entrada não é suficiente, e ex-integrantes não têm acesso.

## Pós-condição

O usuário visualiza a ata salva, os totais de votos e seu próprio voto. Nenhuma informação é gravada.
