# Edge cases — what usually appears only while coding

**Concept.** Most of what goes wrong was not a coding mistake: it was a question
nobody asked. These twelve probes are the questions the code would have asked,
brought to the conversation while the answer is still one sentence.

**Rules defined here:** `DSC-6` … `DSC-8` — the law is the *Invariants* table
below.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| DSC-6 | Every probe is walked over every action and state of the feature, and ends as answered by a source, asked, or not applicable. One never thought about is not "not applicable". Two probes true at once are a case of their own, and it is kept too. | constitutional | `manual` |
| DSC-7 | A case reaches the person only when its answer changes a rule, money, someone's data or what they see, and only once: what they already approved is cited by its id. The rest follows the standard of the skill that owns it, said in one line. | constitutional | `manual` |
| DSC-8 | A case is told as a scene, with who, when and a value, never as a category, and only one the code proves can happen: the screen exists, and the app in it is available to who would use it. Decided, it becomes a rule and a criterion. | constitutional | `manual` |

## The twelve probes

| # | Probe | What to look for | Where the recommendation starts |
|---|---|---|---|
| 1 | **Time** | the last minute, the time zone, midnight, a deadline that passes with the screen open | the server's clock decides, in the organization's time zone |
| 2 | **Two at once** | the last seat, two people on the same record, the change made while the other was reading | one wins, the other is told why (`turystack-architecture-pattern` › `ARC-CON-8`) |
| 3 | **Repeated** | the double tap, the request sent again, the provider's notice twice | it happens once (`turystack-architecture-pattern` › `ARC-IDM-6`) |
| 4 | **Regret** | undo, cancel, refund, reopen — until when, and who pays for it | free until a deadline, the same one the product already uses; after it, the cost is told before confirming |
| 5 | **Changed halfway** | the price, the plan, the permission or the rule changes with something in progress | what is in progress keeps the condition it started with; the new one is for what comes next |
| 6 | **End of life** | deleting what is in use, the person who leaves, the suspended company | what is in use is not deleted; history stays |
| 7 | **Money** | part of the amount, cents that do not divide, a dispute, a debt, a fee | charge or return exactly what the person saw before confirming; the leftover cent goes to the first part |
| 8 | **Empty and many** | the first day, no item, ten thousand of them, a very long name | the empty state says how to start; a list is paged |
| 9 | **Someone else's service** | the bank refuses, takes a day or answers after the person gave up | pending until it answers, and the person sees it |
| 10 | **Abuse and privacy** | who would profit from cheating, who sees what they should not, what is kept for how long | permission per action; another company's record does not exist |
| 11 | **What already exists** | the records from before the rule, and the people used to the old way | the rule is for what is created from now on; the old records stay as they are, and are listed |
| 12 | **Contradiction** | a rule, a decision or a plan limit on the docs that says otherwise | the one already on the docs holds, until the person changes it on its page |

The last column is where to start, never the answer: fit it to this product and say
why (`DSC-15`). In regret, changed halfway, money, what already exists and
contradiction, the person decides, with the recommendation in hand — unless they
already did.

Our own database, queue or server being down is not a case of the product, and is
never asked (`turystack-architecture-pattern` › `ARC-RES-9`).

## Walking them

1. List the actions and the states the feature has, the ones nobody mentioned
   included: who creates it, how it ends, what happens if nobody touches it.
2. Cross each with the twelve, and keep the result where you work, one line per
   probe: *answered by* an id, *asked*, or *not applicable because…*. Twelve lines
   before the first message; a missing line is a probe that was skipped. Look in
   the docs first: a similar feature already answered half.
   Then cross the probes with each other, one more line per pair that can be true
   at once: *4 × 7, cancels after paying half*; *5 × 11, the price changes on a
   booking from before the rule*. Each half answered does not answer the pair.
3. Keep what changes a rule, each with what you would do and why. Order by
   damage: money and data, then what cannot be undone, then what happens every
   day, then the rare.
4. Ask in the order of `04-conversation.md`: the cause first, when it is still a
   guess, then the most damaging. The answers usually settle others.

## A scene, not a category

```text
❌ "E a concorrência?"
✅ "Resta uma vaga às 9h. Ana e Beto confirmam no mesmo segundo. Um dos dois fica
   sem: ele vê outros horários ou entra numa lista de espera?
   → Recomendo: outros horários; lista de espera fica para depois."

❌ "Como tratar reembolso?"
✅ "Carla pagou R$ 300 e cancela 2 horas antes. Devolve tudo, metade ou nada?
   → Recomendo: nada com menos de 24 horas, a mesma regra da LESSON-12."
```

The second form has an answer in one word, and it is already the criterion.

**The scene is proved before it is asked.** Open the code: is there a screen where
Ana confirms, does the app the scene names exist for her, is the state reachable?
The file goes after the question, in parentheses (`apps/customer/src/routes/…`).
A scene that cannot happen today is not a question; when the request itself
brings the screen, say so instead of the file.

## The cases of this product

A probe that found something here will find it again. When a decided case holds
for every feature of its kind ("tudo que é pago devolve em até 7 dias"), propose
it as a rule of the domain that owns it, so the next conversation cites its id
instead of asking.

## Never do

- Taking a number of the examples here (24 hours, R$ 300) as a rule of the
  product: the value comes from its own docs.
- Handing over the list of twelve for the person to fill in (`DSC-7`).
- Marking a probe as not applicable to finish sooner (`DSC-6`).
- Choosing a refund, a deadline or a limit alone because it "looks usual"
  (`DSC-7`): in money and regret the
  recommendation is said, and the person answers.
- Asking about a screen or an app nobody opened in the code (`DSC-8`).
- Bringing back as a question what the person approved (`DSC-7`).
- Asking about a case so rare or so harmless that either answer is fine.
