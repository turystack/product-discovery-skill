# Problem — what hurts, why, and whether this solves it

**Concept.** A request is a solution somebody already chose. Before building it,
find what it is for: the same problem often has a smaller answer, and the wrong
cause turns a good feature into one nobody uses.

**Rules defined here:** `DSC-1` … `DSC-5` — the law is the *Invariants* table
below.

## Invariants

| ID | Law | Class | Gate |
|---|---|---|---|
| DSC-1 | The problem is written in one sentence with who has it, when it happens and what it costs them, and without naming the feature. | constitutional | `manual` |
| DSC-2 | Cause, symptom and solution are told apart. The cause comes from something that happened — a case, a number, a complaint — or it is marked as an assumption. | constitutional | `manual` |
| DSC-3 | When the request does not reach the cause, or a smaller way does, the agent says so once, with the reason and the alternative. The person decides, and the decision is followed without being argued again. | constitutional | `manual` |
| DSC-4 | An assumption is never written as a fact. It says what would prove it wrong and the cheapest way to find out. | constitutional | `manual` |
| DSC-5 | What will be different when it works is named before the solution, as something someone can observe. What stays out is named too, with the reason. | constitutional | `manual` |

## What to find out

Not a questionnaire: most of it is in the request, the docs or the code. Ask only
for the line that is missing and would change what gets built.

| Block | Looking for | A question that works |
|---|---|---|
| Problem | who hurts, how often, what it costs | "Quando isso aconteceu pela última vez? O que você fez?" |
| Cause | why it happens | "O aluno falta porque esquece ou porque não consegue remarcar?" |
| Today | the workaround in use | "Quem resolve isso hoje, e onde: papel, planilha, WhatsApp?" |
| People | who uses it, who pays, who is affected without using it | "Quando o aluno remarca, quem perde o horário?" |
| Result | what changes, and who notices | "Daqui a um mês, o que você olharia para dizer que funcionou?" |
| Alternatives | smaller, different, or nothing | "Um aviso na véspera já resolveria a maior parte?" |
| Assumptions | what is taken as true | "Isso você viu acontecer ou imagina que aconteça?" |
| Out | what does not enter now | "O que pode ficar para depois sem estragar o resto?" |

**Ask about the past, not the future.** "Você usaria?" is always yes. "Como você
fez da última vez?" has an answer.

**The workaround is the specification.** What people do by hand today shows the
real steps, the exceptions and the words. A feature that removes the workaround
and forgets one of its exceptions sends them back to the spreadsheet.

## Getting to the cause

Ask why until the answer is something the product can change, then stop. Two or
three times is usual; past that it becomes philosophy.

```text
pedido      botão de remarcar aula
por quê?    alunos faltam muito                              sintoma
por quê?    quando chove, ninguém sabe se a aula continua    causa
então       avisar o cancelamento por vento ataca a causa;
            remarcar sozinho é útil, mas não reduz a falta
```

```text
pedido      relatório de pedidos atrasados, por e-mail, todo dia
por quê?    o gerente liga para a transportadora de manhã     o que fazem hoje
por quê?    ninguém sabe que atrasou antes do cliente reclamar  causa
então       avisar no momento do atraso; o relatório chega tarde demais
```

One symptom can have more than one cause. List them, say which one the request
reaches and which one you would attack first, and let the person choose.

## Disagreeing once

```text
O botão de remarcar não reduz a falta quando o motivo é o tempo: o aluno só
descobre na praia. Recomendo primeiro o aviso automático com a previsão, que usa
o que já existe, e o botão em seguida. Prefere assim ou mantenho o botão?
```

- The reason is about their problem, never about code being hard.
- The alternative is concrete enough to say yes to.
- "Mantém o botão" ends it: build it well, and keep the cause on the page.
- A risk to money, to someone's data or to the law is the one thing said again,
  before the screen is approved.

## Never do

- Starting from the screen or the table when the problem has no sentence
  (`DSC-1`).
- Accepting "os usuários querem" with no case behind it, or refusing the idea
  because there is none: it is an assumption, so write it as one (`DSC-4`).
- Arguing after the person decided, or building it half-heartedly (`DSC-3`).
- Inventing numbers, personas or research nobody did (`DSC-2`).
