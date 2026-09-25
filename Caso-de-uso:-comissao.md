# Alteração de dados pessoais

## Descrição

O Módulo de Comissões permite a estruturação de grupos de trabalho dentro do BetterMeet. Ele abrange a criação de novas comissões vinculadas a uma organização existente, a visualização e exclusão desses grupos, e a gestão detalhada da equipe de trabalho (adicionar e remover usuários). A gestão da equipe é governada por um sistema de permissões baseado em papéis (ADMINISTRADOR, FACILITADOR, SECRETARIO e MEMBRO), garantindo que apenas membros autorizados possam alterar a estrutura da comissão.


## Autores

Membro da Organização, Administrador da Comissão, facilitador da Comissão e Administrador do sistema

## Pré-condição

O usuário deve estar devidamente autenticado no sistema via token JWT seguro (cabeçalho Authorization: Bearer).

A Organização à qual a comissão pertence deve estar obrigatoriamente com o status de aprovação "ACEITA".

O usuário que tenta criar a comissão ou ser adicionado a ela precisa obrigatoriamente fazer parte do quadro de membros da Organização.

Para gerenciar membros (adicionar/remover) ou excluir a comissão, o usuário logado precisa ter o papel de ADMINISTRADOR ou FACILITADOR na tabela de equipe da respectiva comissão.

## Pós-condição

Na criação (UC01): O registro da comissão é salvo no banco de dados e o usuário criador é automaticamente inserido na equipe com o papel intransferível de ADMINISTRADOR.

Na exclusão (UC02): A comissão e todos os vínculos de equipe associados a ela são removidos permanentemente do banco de dados (efeito cascata).

Na gestão de equipe (UC03): O quadro de membros da comissão é atualizado. O sistema garante a integridade da comissão impedindo que ela fique sem pelo menos um ADMINISTRADOR e impedindo que um FACILITADOR remova ou adicione um ADMINISTRADOR.
## Diagrama Geral de Casos de Uso

flowchart LR
    %% Definição de Estilos
    classDef ator fill:#162126,stroke:#1FD5B5,stroke-width:2px,color:#FFF,shape:circle
    classDef casoUso fill:#0D1B1D,stroke:#557B88,stroke-width:2px,color:#FFF,shape:ellipse

    %% Atores
    OrgMember(["👤 Membro da Org."]):::ator
    AdminComissao(["👑 Admin da Comissão"]):::ator
    Facilitador(["🛡️ Facilitador"]):::ator

    %% Casos de Uso
    UC01(["UC01: Criar Comissão"]):::casoUso
    UC02_List(["UC02: Listar Comissões"]):::casoUso
    UC02_Del(["UC02: Excluir Comissão"]):::casoUso
    UC03_Add(["UC03: Adicionar Membro à Equipe"]):::casoUso
    UC03_Rem(["UC03: Remover Membro da Equipe"]):::casoUso

    %% Relacionamentos - Membro Comum
    OrgMember -->|Cria e se torna Admin| UC01
    OrgMember -->|Visualiza| UC02_List

    %% Relacionamentos - Admin
    AdminComissao -->|Controle Total| UC02_Del
    AdminComissao -->|Gerencia| UC03_Add
    AdminComissao -->|Gerencia| UC03_Rem

    %% Relacionamentos - Facilitador
    Facilitador -->|Apoia gestão| UC03_Add
    Facilitador -->|Remove membros comuns| UC03_Rem

    %% Herança Visual (Facilitador e Admin também são Membros da Org)
    AdminComissao -.->|é um| OrgMember
    Facilitador -.->|é um| OrgMember
