```text
Incremento: 3
Escopo: RF27
Responsável(eis): Miguel Augusto Baptista
Fontes: sistema/better-meet/src/app/manual.tsx; sistema/better-meet/src/app/(tabs)/mais/index.tsx; sistema/better-meet/src/components/PrimeiroAcessoDialog.tsx; sistema/better-meet/src/content/manual/manualUsuario.ts; sistema/better-meet/src/utils/firstAccessWelcome.ts
```

Este bloco é o manual lido dentro do aplicativo. A pessoa abre os capítulos pela aba Mais. No primeiro login neste aparelho, a apresentação também pode abrir o manual. Não há chamada à API.

# Atores

| Ator | Tipo | Generalização | Responsabilidade | Evidência |
|---|---|---|---|---|
| Usuário comum | Humano | Nenhuma | Lê o manual e responde a apresentação inicial na própria conta | `ManualScreen`; `PrimeiroAcessoDialog` |
| Administrador | Humano | Nenhuma | Faz o mesmo na própria conta | A tela não testa `Role` |

## Diagrama

![Diagrama de casos de uso — Acessar o manual](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/images/DCU-Manual.svg)

# UC29 - Acessar o manual

- **Objetivo:** ler, no aplicativo, as orientações de reuniões, organizações e comissões.
- **Atores:** Usuário comum e Administrador, cada um na própria conta.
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
- **Relações UML:** associações com Usuário comum e com Administrador. Não há `include`, `extend` ou generalização.
- **Rastreabilidade:** `ManualScreen` e `PrimeiroAcessoDialog`;

---

```text
Incremento: Entrega final
Escopo: RF62 (UC53)
Responsável(eis): Bruno Soares Machado
Fontes: sistema/better-meet/src/app/manual.tsx; sistema/better-meet/src/utils/manualPdf.ts; sistema/better-meet/src/utils/manualPdf.web.ts; sistema/better-meet/src/utils/manualPdfHtml.ts; sistema/better-meet/src/content/manual/manualUsuario.ts
```

## Diagrama do UC53

O diagrama mostra os atores que exportam o manual. A tela não diferencia os papéis da plataforma, e não há relações `include`, `extend` ou generalização.

![Diagrama de casos de uso — Exportar manual em PDF](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/images/DCU-Exportar-Manual-PDF.svg)

# UC53 - Exportar manual em PDF

- **Objetivo:** obter o manual do usuário em um arquivo PDF, com o texto e as capturas de tela.
- **Atores:** Administrador e Usuário comum.
- **RF relacionado:** [RF62](https://github.com/MiguelIFSP/BRTPDS2-PROJETO-E-DESENVOLVIMENTO-DE-SISTEMAS-2/wiki/RF62). RNF64.
- **Justificativa:** A pessoa usuária pode enviar o manual em PDF a uma Inteligência Artificial (IA) e perguntar como realizar um processo específico, sem precisar percorrer todo o manual manualmente. O envio é feito pela própria pessoa, fora do Better Meet; o aplicativo não envia o manual a nenhum serviço de IA. As respostas dependem da ferramenta escolhida e podem conter erros; em caso de divergência, vale o manual do aplicativo.
