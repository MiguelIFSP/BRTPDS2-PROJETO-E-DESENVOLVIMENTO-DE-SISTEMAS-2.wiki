# Redigir ata

## Descrição

Este caso de uso ocorre quando o administrador ou o secretário da comissão, depois de registrar a entrada na reunião, abre a opção Ata de reunião e redige ou edita o texto da ata no editor, com formatação textual, parágrafos e tabelas, usando a barra de ferramentas horizontal (histórico, texto, fonte, títulos, alinhamento, listas, recuo e tabelas). Ao salvar, o sistema sanitiza o conteúdo e disponibiliza a ata para votação; não há etapa separada de publicação. Alterar o texto incrementa a versão da ata e remove os votos de forma atômica, e o aplicativo pede confirmação quando há votos carregados na tela; salvar um texto idêntico não altera a versão nem os votos. Se a ata foi alterada por outra pessoa ou o texto não tem conteúdo visível, o sistema recusa a gravação (409 para a versão desatualizada), o aplicativo preserva o rascunho e orienta a atualizar, e atualizar ou sair com alterações locais exige confirmação.

Identificador deste caso de uso nos documentos do incremento: UC17.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF16) relacionado à ata de reunião.

## Atores

Administrador da comissão e Secretário da comissão

## Pré-condição

O usuário deve estar autenticado, ter vínculo atual com a comissão, ter registrado entrada na reunião e ter o cargo de administrador ou secretário da comissão. O perfil global de administrador do sistema não substitui essas condições. A versão enviada deve ser a versão atual da ata.

## Pós-condição

A ata fica salva e disponível para consulta e votação pelos integrantes com acesso. Se o texto mudou, a versão é incrementada e os votos anteriores são removidos; se o texto era idêntico, a versão e os votos permanecem. Em caso de recusa, nada é gravado e o rascunho é preservado no aplicativo.
