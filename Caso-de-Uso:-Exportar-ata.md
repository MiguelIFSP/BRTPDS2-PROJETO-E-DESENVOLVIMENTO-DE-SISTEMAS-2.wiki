# Exportar ata

## Descrição

Este caso de uso ocorre quando um integrante da comissão, com acesso à leitura, aciona o botão Exportar PDF ao final do conteúdo da ata. O sistema gera um documento A4 com cabeçalho do BetterMeet, título, data da reunião e o conteúdo da ata salva. No celular, o PDF é gravado no cache do aplicativo e entregue ao recurso de compartilhamento do sistema; na web, abre-se uma janela só com o documento da ata e o diálogo de impressão, para salvar como PDF. O botão fica desabilitado quando não há ata salva, e toques repetidos são ignorados durante a exportação. Quem tem alterações locais é informado de que o PDF usa a versão salva. Em caso de falha, o aplicativo informa o erro e permite nova tentativa; cancelar o compartilhamento não exibe confirmação.

Identificador deste caso de uso nos documentos do incremento: UC20.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF16) relacionado à ata de reunião.

## Atores

Administrador, Secretário, Facilitador e Membro da comissão (com registro de entrada na reunião)

## Pré-condição

O usuário deve estar autenticado, ter vínculo atual com a comissão e registro de entrada na reunião, e a ata deve ter sido salva. O recurso de geração de PDF e compartilhamento deve estar disponível no dispositivo.

## Pós-condição

O PDF da versão salva da ata é disponibilizado para salvar ou compartilhar. O texto, a versão e os votos da ata não são alterados, e nenhum registro de envio ou download é gravado.
