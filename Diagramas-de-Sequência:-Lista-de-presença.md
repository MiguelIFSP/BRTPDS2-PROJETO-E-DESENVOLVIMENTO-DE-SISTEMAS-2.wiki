# Diagramas de Sequência: Lista de presença

A implementação é uma prévia com dados fictícios e versões em memória, sem chamadas à API ou gravação no banco.

## UC-LP01 — Visualizar prévia da lista (RF-LP02)

```mermaid
sequenceDiagram
    actor U as Usuário
    participant T as Tela
    participant E as Estado local
    U->>T: Abrir a lista de presença
    T->>E: resetPreview()
    E->>E: Recriar exemplos final e parcial
    E-->>T: Histórico e versão final selecionada
    T->>T: Limpar rascunho e carregar observações
    T-->>U: Cabeçalho, participantes, horários e status
    T-->>U: Editor, resumo e aviso de dados fictícios
    Note over T,E: Voltar à tela restaura os exemplos iniciais.
```

## UC-LP04 — Marcar presença e revisar adesão (RF-LP06)

```mermaid
sequenceDiagram
    actor U as Usuário
    participant T as Tela
    participant E as Estado local
    T-->>U: Cinco status e observação por participante
    U->>T: Escolher status ou editar observação
    T->>E: Guardar marcações no rascunho
    E-->>T: Marcações da revisão
    T->>T: Calcular presentes e percentual de adesão
    T-->>U: Atualizar editor e resumo
    T-->>U: Bloquear compartilhamento até salvar ou descartar
    Note over T,E: Registros originais permanecem intactos.
```

## UC-LP02 — Salvar revisão em versão local (RF-LP03)

```mermaid
sequenceDiagram
    actor U as Usuário
    participant T as Tela
    participant E as Estado local
    U->>T: Salvar lista simulada
    T->>T: Validar marcações e observações
    alt Dados inválidos
        T-->>U: Exibir erros junto aos campos
    else Dados válidos
        T-->>U: Pedir confirmação
        opt Usuário confirma
            U->>T: Confirmar salvamento
            T->>E: Copiar snapshot e guardar marcações separadas
            E->>E: Criar nova versão preservando as anteriores
            E-->>T: Selecionar a nova versão
            T-->>U: Exibir versão salva e mensagem de sucesso
        end
    end
```

Cancelar a confirmação preserva o rascunho. As observações têm limite de 2.000 caracteres.

## UC-LP03 — Consultar histórico e compartilhar versão (RF-LP03 e RF-LP04)

Com alterações pendentes, trocar de versão exige confirmar o descarte. Cancelar mantém a revisão atual. Compartilhar e exportar exigem uma versão sem alterações pendentes.

```mermaid
sequenceDiagram
    actor U as Usuário
    participant T as Tela
    participant E as Estado local
    participant S as Recurso do sistema
    U->>T: Escolher versão e confirmar descarte, se necessário
    T->>E: selectVersion(id)
    E-->>T: Versão salva selecionada
    U->>T: Compartilhar texto ou CSV
    T->>T: Formatar versão e incluir aviso de dados fictícios
    alt Navegador
        T->>S: Copiar texto ou baixar arquivo CSV
    else Dispositivo móvel
        T->>S: Compartilhar texto ou conteúdo textual do CSV
    end
    S-->>T: Resultado ou erro
    T-->>U: Apresentar resultado da operação
```

Falhas geram uma mensagem em português. Compartilhar não altera as versões nem envia e-mail automaticamente.

## RF-LP01 — Consolidação dos registros

Função pura preparada e testada no backend, ainda não utilizada pela prévia.

```mermaid
sequenceDiagram
    participant C as Chamador técnico
    participant N as consolidateListaPresenca
    C->>N: Fonte e instante de geração
    N->>N: Validar dados e excluir recusados
    N->>N: Consolidar horários, status e totais
    N-->>C: Snapshot independente ou erro
```

RF-LP05 permanece como integração futura com os módulos reais e a persistência.
