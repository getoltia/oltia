---
name: oltia-quiz
description: Build a quiz on an Oltia site that ends in a lead — "descubra seu perfil", diagnostic, product recommender, readiness test, quiz funnel for ads — with a score, a result and the visitor's contact, no backend. Oltia stores each completed quiz as a lead (answers, score, result), sends it to a webhook (CRM, Zapier, Make, n8n) and exports it to Excel. Use when the user mentions quiz, questionário, teste de perfil, diagnóstico, "descubra seu…", funil de quiz, qualificar leads com perguntas.
---

# Quiz that ends in a lead

A quiz on Oltia is a **form with metadata**, not a new product: same endpoint, same leads, same export, same webhook. The page asks the questions, computes a score and a result in the browser, and posts the answers plus the contact. Read `oltia-forms` for everything about leads (refusals, preview check, webhook, LGPD); this skill covers what a quiz adds.

**Names in English:** URLs, page paths, slugs and form/field names are in English by default; use Portuguese ones only when the user explicitly asks. The page copy follows the audience: if the language of the site's content is not clear, ask the user once.

## 1. Ask before building

- **What does the visitor get at the end?** A result with a name ("Perfil Explorador") and a next step (a product, a WhatsApp message, a page). A quiz without a payoff gets abandoned.
- **How many questions?** 4 to 8. Each one costs completions. Hard cap 15 in the template (a form takes 40 fields).
- **What will the customer do with the result?** Segment the follow-up, route to a seller, personalize the offer. That decides the results to define.
- **Contact at the end, not the start.** The visitor has already invested; ask name and WhatsApp or e-mail on the last step.

## 2. Build it

**Starting from the Oltia template?** Use `<OltiaQuiz>` (`src/components/oltia/OltiaQuiz.astro`, with `OltiaField` for the contact fields in the slot):

```astro
<OltiaQuiz name="quiz-profile" next="/thank-you"
  questions={[{ id: "rotina", text: "Como é a sua rotina?", options: [{ label: "Corrida", points: 3 }, { label: "Tranquila", points: 1 }] }]}
  results={[{ id: "leve", title: "Perfil Leve", min: 0 }, { id: "intenso", title: "Perfil Intenso", min: 3 }]}>
  <OltiaField name="name" label="Nome" required autocomplete="name" />
  <OltiaField name="whatsapp" label="WhatsApp" type="tel" required autocomplete="tel" />
</OltiaQuiz>
```

- One question at a time with progress, back button, keyboard and screen reader friendly; without JavaScript all questions show and the lead still arrives (without a score).
- A result is the one with the highest `min` the score reaches; one result needs `min: 0`.
- After sending, the visitor lands on `next?result=<result id>`. Make `/thank-you` read it (`q.get("result") ?? q.get("resultado")`: quizzes built before the English names send `?resultado=`) and show that result's title, text and call to action. Keep `/thank-you` `noindex`.

**Without the component**, any quiz UI works: post to `/_oltia/forms/<name>` (lowercase letters, digits, `-`, `_`) with one field per answer and two reserved fields:

| field | content |
|---|---|
| `_quiz_score` | the score, a number (anything else is dropped) |
| `_quiz_result` | the result's name, up to 200 characters (longer is cut) |

They are never stored as ordinary fields: they become `quiz: { score, result }` on the lead. Answer fields follow the forms rules (names are the spreadsheet columns, values up to 5,000 characters, no password or card names).

## 3. Know what the score is

**The score and result are computed in the visitor's browser and sent by it**, so anyone can send any value. Use them to segment and personalize the follow-up, never to decide a price, a prize, a discount, or who is eligible for anything. If it must be enforced, the customer's own backend has to recompute it from the answers (the answers are the lead's fields).

Only a **completed** quiz becomes a lead. Oltia keeps no per-question funnel or abandonment: that is the customer's analytics (`oltia-analytics`: fire an event per step, e.g. `quiz_step`, and `generate_lead` on submit, which `<OltiaQuiz event>` already does).

## 4. Check on a preview, then publish

1. `oltia preview --local` (in the background), open `http://localhost:4322/` and answer the quiz as a visitor (phone-sized window too), including going back and changing an answer. The local preview accepts the form and keeps nothing.
2. To see the lead itself, upload a preview when the user agrees (`oltia deploy --preview`) and answer it there: within a minute the lead is in `list_form_submissions` (CLI `oltia forms list`) marked `test`, with `quiz.score` and `quiz.result`.
3. Check `/thank-you?result=<id>` for every result id.
4. Show the customer the quiz and the lead, then `oltia deploy`.

## 5. The customer's results

Same tools as forms (`get_forms`, `list_form_submissions`, `export_form_submissions`, `create_webhook_endpoint` with `form.submitted`). Differences:

- The list shows `quiz: { score, result }` on each quiz lead.
- The Excel/CSV gets two columns, **Nota do quiz** and **Resultado do quiz**, only when the export has a quiz lead.
- The webhook's `data` gains `quiz: { score, result }` (absent on a plain form), so the customer's CRM can tag the lead by result.

Quiz leads count against the plan's monthly `formSubmissions` like any lead, and the same LGPD rules apply: the answers can reveal health, finances or other sensitive data, so ask only what the offer needs, say what it is for on the page, and erase on request (`delete_form_submissions`, `match`).
