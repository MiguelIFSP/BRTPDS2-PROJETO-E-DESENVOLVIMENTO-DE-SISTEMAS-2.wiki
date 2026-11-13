# Votar na ata

## Descrição

Este caso de uso ocorre quando um integrante da comissão, com acesso à leitura, deseja aprovar ou reprovar a ata depois de ela ser salva. O sistema registra um voto por integrante e permite a troca de voto; a tela exibe os totais e o voto do próprio usuário. Votar antes de existir ata é recusado, e o voto sobre uma versão desatualizada da ata recebe 409, caso em que o aplicativo orienta a atualizar. Alterar o texto da ata remove os votos existentes. Não há quórum, encerramento da votação nem resultado coletivo automático, pois essas regras não foram solicitadas.

Identificador deste caso de uso nos documentos do incremento: UC19.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF16) relacionado à ata de reunião.

## Atores

Administrador, Secretário, Facilitador e Membro da comissão (com registro de entrada na reunião)

## Pré-condição

O usuário deve estar autenticado, ter vínculo atual com a comissão e registro de entrada na reunião, e a ata deve ter sido salva. A versão enviada deve ser a versão atual da ata.

## Pós-condição

O voto do integrante (aprovado ou reprovado) fica registrado sobre a versão atual, substituindo o voto anterior, se existir, e os totais são atualizados.
