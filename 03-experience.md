# Experience — how the frontend starts

**Concept.** The problem already says a lot about the screen: how often, in a
hurry or calmly, on the phone or at a desk, alone or in a queue. This section
turns that into a suggestion — the flow and the pattern — before anyone draws.
`turystack-ux-pattern` composes the screen from there.

With nothing new on a screen — a field, a rule, a defect, a routine — this section is
skipped, and the conversation says so in a line.

**Rules defined here:** `DSC-9` · `DSC-10` — the law is the *Invariants* table
below.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| DSC-9 | When the request brings a new screen or a new flow, the experience is suggested from the use — who, where, how often, what a mistake costs — with a reason that names it. What the product already does for the same job is the first option; a different way says what it gains. | constitutional | `manual` |
| DSC-10 | The suggestion is a flow and a pattern, never a composition: which type of screen, in which order, what is decided on each. Components, position, text and states belong to `turystack-ux-pattern`, and neither is written into the docs. | constitutional | `manual` |

## From the use to the pattern

| The use | Starts as | Reference in `turystack-ux-pattern` |
|---|---|---|
| Many similar decisions a day (approve, check, call) | a queue: what waits first, the action on the row | `03-list.md` |
| "How are we doing?", once a day | few numbers, and what asks for attention today | `02-dashboard.md` |
| Finding one among many, then acting on it | a list with search and filters, and the detail beside it | `03-list.md`, `05-detail.md` |
| Doing it for the first time, with choices that depend on each other | steps, with a review before the end | `07-wizard.md` |
| Changing one thing, often | in place, or a short form over the list | `06-form.md`, `08-overlays.md` |
| An action that reaches other people or money | a confirmation that says what will happen | `08-overlays.md` |
| Paying | summary, who pays, method, result | `15-checkout.md` |
| Talking until it is settled | a conversation tied to the record | `10-chat.md` |
| Nobody has to look: it only matters when it fails | **no screen**: a notice, and a place to see the history | `11-states.md` |

The last row is the one most often forgotten. The best screen may be none: a
routine that solves it alone, a notice at the right time, or one more field on a
screen that exists.

## What to settle before a screen is drawn

- **Where it is born.** Inside something people already open, or a new place?
  A new menu item is the most expensive answer.
- **The first time.** Nothing registered yet: what does the person do first?
- **The common path.** Count the steps of the case that happens every day. The
  rare case may cost more, never the daily one.
- **Who else sees it.** The customer, the team and the backoffice see different
  sides of the same fact; name what each gets to know.
- **Signed out.** In a public app, how far does someone go before signing in, and
  do they come back to the same point?

## The suggestion

One recommended, one alternative, each with what it costs. A flow in text is
enough; the running screen comes in the Design, where a person uses it
(`turystack-harness` › `HRN-38`).

```text
Remarcar acontece no celular, na praia, com pressa.

→ Recomendo: do aviso direto para três horários sugeridos; um toque confirma.
     aviso de vento → 3 horários livres → confirmado
     Resolve em dois toques, sem agenda. Quem quer outro dia abre a agenda dali.

  Alternativa: abrir a agenda completa.
     Mais liberdade; mais lento para o caso de todo dia.
```

## Never do

- Suggesting a dashboard, a wizard or an AI chat because it is the usual shape,
  with no line of the use behind it (`DSC-9`).
- Three or more options: it hands the person the design (`DSC-9`).
- Colour, component or position here (`DSC-10`).
- A second way of doing what the product already does (`DSC-9`).
