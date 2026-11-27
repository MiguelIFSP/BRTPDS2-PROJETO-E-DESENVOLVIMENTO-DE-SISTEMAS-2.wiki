```text
Incremento: 3
Escopo: RF29
Responsável(eis): Miguel Augusto Baptista
Fontes: sistema/better-meet/src/app/manual.tsx; sistema/better-meet/src/app/(tabs)/mais/index.tsx; sistema/better-meet/src/components/PrimeiroAcessoDialog.tsx; sistema/better-meet/src/content/manual/manualUsuario.ts; sistema/better-meet/src/utils/firstAccessWelcome.ts
```

Este bloco é o manual lido dentro do aplicativo. A pessoa abre os capítulos pela aba Mais. No primeiro login neste aparelho, a apresentação também pode abrir o manual. Não há chamada à API.

# Atores

| Ator | Tipo | Generalização | Responsabilidade | Evidência |
|---|---|---|---|---|
| Usuário | Humano | Nenhuma | Lê o manual e responde a apresentação inicial na própria conta | `ManualScreen`; `PrimeiroAcessoDialog` |
| Administrador | Humano | Usuário | Faz o mesmo na própria conta | A tela não testa `Role` |

## Diagrama

![Manual do usuário](Diagramas/DCU-Manual.svg)

# UC29 - Acessar o manual

- **Objetivo:** ler, no aplicativo, as orientações de reuniões, organizações e comissões.
- **Atores:** Usuário. O Administrador também, pela generalização, na própria conta.
- **RF relacionado:** RF29. RNF14.
- **Gatilho:** toque em **Abrir manual do usuário**, na seção **Ajuda** da aba Mais, ou toque em **Sim, quero aprender** na apresentação inicial.
- **Entradas:** sessão. Não há formulário.
- **Pré-condições (deste caso):** a pessoa está autenticada. A apresentação só aparece no primeiro login desta conta neste aparelho.
- **Fluxo principal:**
  1. Na aba Mais, **Abrir manual do usuário** abre `/manual`.
  2. `ManualScreen` mostra os capítulos de `MANUAL_USUARIO`: Começar a usar; Organizações e comissões; Reuniões; Lista de presença; Ata e votações; Conta, avisos e aparência.
  3. Cada capítulo traz o texto e os passos numerados.
- **Fluxos alternativos e erros:** no primeiro login, o diálogo **Bem-vindo ao Better Meet!** oferece **Sim, quero aprender**, que abre o manual, e **Não / Fechar**. Tocar fora ou voltar também fecha. As duas saídas gravam que a apresentação já foi vista. Falha ao ler ou gravar essa marca só escreve aviso no console. A navegação segue.
- **Pós-condições (deste caso):** nenhuma gravação no banco. A apresentação não volta nesta instalação para essa conta.
- **Relações UML:** associação com Usuário. Administrador alcança o caso pela generalização.
- **Rastreabilidade:** `ManualScreen` e `PrimeiroAcessoDialog`;
