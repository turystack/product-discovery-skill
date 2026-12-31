# Conversation — when it runs, how it asks, when it stops

**Concept.** The value is in the questions nobody had asked, and it is lost when
they come in bulk or do not change anything. Look first, ask little, always with
a recommendation, and stop when no answer left would change a rule.

**Rules defined here:** `DSC-11` … `DSC-15` — the law is the *Invariants* table
below.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| DSC-11 | A round has at most three questions, all answerable now, the most damaging first. Each carries its scene, why it matters and a recommended answer that "sim" accepts. | constitutional | `manual` |
| DSC-12 | Facts are looked up, decisions are asked. A behaviour reported as wrong is checked in the code, at the rule that covers it, even when the page is clear. The agent never answers its own question, and silence decides nothing. | constitutional | `manual` |
| DSC-13 | A decision goes to the docs in the turn it is made, as a rule and a criterion with their ids; what only the one yes of *only talk* decides is shown there with its id and written in the turn of the yes. The reason of the feature goes to *Por que existe*, on the Overview of its domain. The conversation itself is not written anywhere. | constitutional | `manual` |
| DSC-14 | It stops when no open question would change a rule, a permission, money or the flow. The agent then says in a few lines what was understood and what is still a guess, and the person confirms: here in *building together*, and in *only talk* inside the one message that closes the conversation, where a question still left sits on the case it changes (`turystack-harness` › `HRN-57`). | constitutional | `manual` |
| DSC-15 | Every question and every finding — a doubtful cause, an edge case, a contradiction, an assumption, a flow — comes with the agent's own recommendation and its reason in one line. When the facts are not enough to be sure, it still recommends and says what would change its mind. | constitutional | `manual` |

## When it runs, and how deep

By what it reaches, never by how long the request is:

| Reach | Example | Runs |
|---|---|---|
| **None or small** | a text, a colour, a defect, one more optional field, a limit from 5 to 10 | no — say so in a line and go on |
| **Medium** | a new action on something that exists, a new state, a screen for another audience | problem in one round; the probes that apply; the experience when there is a screen |
| **Large** | a new feature or product, anything that charges, crosses domains, or changes what is already in progress for people | everything, in as many rounds as it takes |

One line of these makes it at least medium, however small it looks: it moves
money, changes who can do or see something, reaches records that already exist,
or cannot be undone. When in doubt, look for five minutes and decide with what
you found.

**Medium or large** is settled by the last row: one line of it true is large, even
for a single button; none is medium, however many screens it touches. Money that
is only shown does not charge, and data joined from another domain does not cross
it: both stay medium.

**A defect and a new rule in one request** are two things, each on its own path
(`turystack-harness` › `HRN-52`): the defect restores what was decided and goes
straight; only the rule comes through here, and its size is measured without the
defect.

A person who says "só faz" gets it done: the questions of money, data and what
cannot be undone are still asked, in one round, and the rest follows the
recommendation, listed as such.

## Look before asking

Read the domain's pages, Decisões, the glossary and whatever the person sent. Open
the code where the docs are silent, where two pages disagree, and always when the
person reports a behaviour: the page says what should happen, and they are saying
it does not. Find the rule that covers it and read the lines that apply it. Either
the code breaks the rule, a defect, or it follows it, and the rule is what they
want changed. Stop when you can say what the product does today for this case. A word of the request with two
meanings ("aula": the booking or the balance?) is settled first. Then open with
what you understood, not with a question:

```markdown
**Entendi:** o aluno falta quando o vento muda e ninguém avisa. A escola perde o
horário do instrutor.

**Já está decidido:** cancelamento com menos de 24 horas não devolve (`LESSON-12`).

**Ainda é suposição:** que o aluno remarcaria se soubesse antes. Você citou dois casos.
→ Recomendo: lançar só o aviso numa escola por duas semanas e contar as faltas.

**Um caminho menor:** só o aviso, sem remarcar pelo app nesta primeira versão.
→ Recomendo começar assim: é o que ataca a causa, e já usa as notificações prontas.

Rodada 1 — responda "sim" para aceitar, ou corrija.

1. **O vento conta como cancelamento da escola?** Hoje a `LESSON-12` cobraria do aluno
   uma aula que a escola não deu. → Recomendo: sim, remarca sem custo.
2. …
```

## A round

- **The first slot is the problem**, when its cause is still a guess; the others go
  to the most damaging cases that hold whatever the cause turns out to be.
- **At most three**, all independent. One that depends on another waits.
- **A cause is asked as a guess to confirm**, so "sim" still works: the scene you
  believe in, your recommendation, and room for the real case.
- **The recommendation is an opinion**, taken from the problem, the docs and how
  similar products solve it: "depende" is not one. It is chosen for this product,
  and the reason fits in one line (`DSC-15`).
- **The recommendation agrees with the question.** Read both again: "sim" has to
  mean the recommended answer, never its opposite.
- **Two or three options at most**, when it is not a yes or no.
- **In the person's words.** No table, endpoint, state or event name in a
  question; the file that proves its scene comes after it (`DSC-8`).
- **A vague answer gets one follow-up**, with a scene. Then it becomes an
  assumption, written as one.
- **A new answer that contradicts an old one** is shown right away, with both.

The opening fits one screen: about 25 lines. *Um caminho menor* appears only when
there is one, and the cause is written as yours when the person gave none.

What was found and waits for a later round is listed in one line each, already
with its recommendation. Saying nothing about one is not a yes: it comes back in
the closing summary, to be confirmed with the rest (`DSC-12`).

```markdown
**Para depois, já com o que eu faria:**
- Até quando dá para remarcar → até 2 horas antes, como no cancelamento.
- Quem não tem conta → recebe o aviso por e-mail.
```

After the discovery, what is left to write the pages — permissions, validations,
effects of each action — is asked in the rounds of the docs
(`turystack-harness` › `HRN-45`).

## What it leaves

**When the ids are written.** What a round decided is on its page before the next
message, so the one message of *only talk* cites an id that already opens. A
rule that is still a recommendation there takes the next free id of its domain,
marked *(nova)*, and goes to the page in the turn of the yes, with that same id.
A refused one gives the number back: it was never on a page.

**On the docs, in the same turn** (`turystack-harness` › `HRN-3`): the rules and
criteria on their entity or flow page, what stays out in *Fora do escopo*, and
one row in *Por que existe* (`turystack-blueprint` › `DOC-21`):

```mdx
## Por que existe

| O quê | Problema | Causa | Como saber que funcionou |
|---|---|---|---|
| Aviso de vento | A escola perde o horário quando o aluno falta | Ninguém avisa que a aula caiu | Faltas em dia de vento caem pela metade |
```

An assumption that holds the cause up ends its cell with *(suposição)*. That row is
the record of the discovery: every medium or large task names it in `discovery`,
with the reach found above in `size` (`turystack-harness` › `BRD-12`).

**In the conversation**, before moving on. In *only talk* the same lines open the
one message, with the test cases and the deliveries (`turystack-harness` › `HRN-57`),
and the last question is the one there:

```markdown
**Vamos fazer:** aviso automático na véspera e 2 horas antes, com três horários.
**Decidido agora:** `LESSON-18` vento é cancelamento da escola; `LESSON-19` aviso só a quem confirmou.
**Fica de fora:** lista de espera.
**Ainda é suposição:** o aluno remarca se souber antes. 
Recomendo medir duas semanas numa escola antes de abrir para todas.
**Começa por:** do aviso para três horários sugeridos.

Posso seguir para o contrato e a tela?
```

## Never do

- Pointing at a problem and stopping there: a finding with no recommendation
  hands the person the work (`DSC-15`).
- Asking what the docs, the code or the message already answers (`DSC-12`).
- A round of ten, or one question at a time when three are ready (`DSC-11`).
- Answering a report of wrong behaviour from the page alone (`DSC-12`).
- A question whose two answers lead to the same product (`DSC-14`).
- Going on to the screen with the summary unanswered (`DSC-14`).
- Leaving a decision only in the chat (`DSC-13`).
- Running the whole of it to change a label (`DSC-14`): the size decides.
