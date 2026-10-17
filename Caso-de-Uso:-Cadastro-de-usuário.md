# Descrição
Este caso de uso ocorre quando o usuário deseja realizar seu cadastro no sistema ou solicitar acesso a uma organização. O usuário deverá informar os dados necessários para o cadastro ou para a solicitação de acesso, e o sistema deverá validar e registrar as informações fornecidas.

Para maiores informações sobre os requisitos, consulte o [RF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF01) relacionado ao Cadastro de Usuários.

# Autores
Usuário/Administrador

# Pré-condição
Para realizar o cadastro, o usuário não deve possuir uma conta cadastrada no sistema. Para solicitar acesso, o usuário deve estar cadastrado e autenticado no sistema.

# Pós-condição
O cadastro do usuário é registrado no sistema ou a solicitação de acesso é registrada para posterior análise e autorização.

<img width="1066" height="594" alt="image" src="https://github.com/user-attachments/assets/03012a61-7000-49f8-89d2-9435bac8847c" />

```mermaid
flowchart TB
    subgraph UC["UC"]
        direction TB

        U["Usuário"]
        A["Administrador"]

        C(["Cadastrar no sistema"])
        S(["Solicitar acesso"])
        G(["Gerenciar usuários"])

        U --- C
        U --- S
        A --- G
    end
```