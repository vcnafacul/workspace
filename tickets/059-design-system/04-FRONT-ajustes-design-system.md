---
titulo: Ajustes do design system na develop-v2
area: FRONT
repos: [client-vcnafacul]
status: em-revisao        # aberto → em-andamento → em-revisao → concluido | cancelado
responsavel: GessioMori
depende_de: [059/01]
prs: [vcnafacul/client-vcnafacul#985] # vcnafacul/<repo>#N, preenchido pelo abrir-pr
natureza:
---

## Objetivo

Aplicar os ajustes decididos depois que o card 01 entrou na `develop-v2` (#967). Cada ajuste é uma decisão
da [spec](spec.md) §1.2 e um commit. Tudo vai num PR só para a `develop-v2`.

## Critérios de aceite

- [x] Branch `fix/059-04-ajustes-design-system`, a partir da `develop-v2`, com PR para a `develop-v2`.
- [ ] D23: o `orange-700` é `#B35300` em `tokens.css` e `palette.ts`, e o `contrast.test.ts` usa 4,45:1 como
  mínimo para os pares de texto. A página de cores e a guia de acessibilidade do Storybook dizem 4,45:1.
- [ ] D24: o `--cta` é `orange-500` (`#FF7600`) com texto branco, e o `contrast.test.ts` registra o par
  como exceção nomeada (2,66:1). A página de cores do Storybook registra a exceção.
- [ ] Correção (sem decisão nova): no menu lateral da dash, os ícones do lucide ficam só no traço (1,5, em
  `muted-foreground`, `primary` na página aberta). Os desenhos das matérias seguem preenchidos. Antes, o
  `fill-*` deles preenchia os ícones de traço, que ficavam sólidos e escuros.
- [ ] Correção: na home, o texto de apoio do pré-cadastro ("Receba avisos…") passa de `text-caption`
  (12px) para `text-body` (14px). O codemod tinha trocado `text-xs md:text-sm` por `text-caption`.
- [ ] `yarn test` (suíte inteira), `yarn build` e `yarn build-storybook` passam.

## Notas

- Ajuste novo entra aqui como mais uma decisão na §1.2 da spec e mais um critério de aceite.

- [ ] Afeta a arquitetura? → atualizar docs/arquitetura.md neste card
