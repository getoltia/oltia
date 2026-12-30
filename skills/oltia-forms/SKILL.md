---
name: oltia-forms
description: "Put a form on an Oltia site and handle the leads it collects — contact, quote request, newsletter, waiting list, lead capture page — with no backend: Oltia stores each submission, sends it to a webhook (CRM, Zapier, Make, n8n) and exports it to Excel or CSV; also erasing a person's data on request (LGPD). Use when the user mentions formulário, form, contato, orçamento, captura, leads, cadastro, lista de espera, newsletter, \"receber os contatos do site\", \"onde vejo quem preencheu\", \"planilha de leads\", exportar leads, mandar leads para o CRM, webhook de formulário, or a visitor asking to have their data deleted."
---

# Forms and leads on Oltia

Any HTML form on the site that posts to the site's own address is received and stored by Oltia. No backend, no form service, no script, no secret in the site. The customer reads the leads through you (MCP or CLI), exports them to Excel, and can have each one sent to a URL as it arrives. Oltia is not a CRM: no lead status, owner or pipeline (that lives in the customer's own tool, through the webhook).

**Names in English:** URLs, page paths, slugs and form/field names are in English by default; use Portuguese ones only when the user explicitly asks. The page copy follows the audience: if the language of the site's content is not clear, ask the user once.

## 1. Ask before building

- **What is the form for?** Contact, quote, newsletter, waiting list, a lead magnet. One purpose per form.
- **What to collect?** Only what the customer will actually use, usually name plus e-mail or WhatsApp. Every extra field costs leads.
- **What happens next for the visitor?** A thank-you page (`/thank-you`) with the next step: "vamos te chamar no WhatsApp", the download, the group link.
- **Where should the leads go?** Just stored and exported (default), or also sent to a CRM, Zapier, Make, n8n (section 5).

## 2. Build the form

**Starting from the Oltia template?** It already has `OltiaForm` and `OltiaField` (`src/components/oltia/`), a `/contact` page, `/thank-you` and a starter `/privacy`: adapt those instead of writing a form from scratch.


```html
<form method="post" action="/_oltia/forms/contact" data-oltia-event="generate_lead" data-oltia-form="contact">
  <label>Nome <input name="name" required autocomplete="name"></label>
  <label>WhatsApp <input name="whatsapp" type="tel" required autocomplete="tel"></label>
  <label>E-mail <input name="email" type="email" autocomplete="email"></label>
  <input type="text" name="_gotcha" tabindex="-1" autocomplete="off" hidden>   <!-- anti-spam: always empty -->
  <input type="hidden" name="_next" value="/thank-you">                          <!-- the site's thank-you page -->
  <button type="submit">Quero receber</button>
  <p><small>Usamos seus dados só para falar com você sobre isso. <a href="/privacy">Privacidade</a></small></p>
</form>
```

- **Form name** (`/_oltia/forms/<name>`): lowercase letters, digits, `-`, `_`, up to 40. One name per form (`contact`, `quote`, `newsletter`, `waitlist`) so leads stay separated.
- **Field names become the spreadsheet columns:** plain words (`name`, `email`, `whatsapp`, `company`, `message`). Up to 40 fields, 5,000 characters each.
- **Fields starting with `_` are instructions, never stored:** `_gotcha` (keep it, always empty: a robot that fills it is ignored), `_next` (a path of the same site; without it Oltia shows a short "Recebemos sua mensagem" page).
- **Never** a password, card number, CVV or PIN field (Oltia refuses the whole submission: forms are not for payments or logins), and no file upload.
- **Campaign:** hidden `utm_source`, `utm_medium`, `utm_campaign` fields filled from the landing URL (keep them in `sessionStorage` on arrival) record where each lead came from. Without them Oltia uses the query string of the page the form is on.
- **Marketing consent** (newsletter, offers): a checkbox, unchecked by default, saying what they will receive. Its value is stored with the lead.
- **Accessible and mobile:** a visible `<label>` per field, the right `type` and `autocomplete`, a big submit button, the error and success states readable.
- **Measured:** `data-oltia-event="generate_lead"` (or `newsletter_signup`, `contact`) on the `<form>` sends the conversion to the customer's analytics on submit (`oltia-analytics`). Build a real `/thank-you` page: Meta and Google conversions are often counted on it. Mark it `noindex` (`<Base noindex>` in the template): `oltia seo` accepts it there, and the edge keeps it out of `sitemap.xml`. Oltia learns the thank-you page from the form's `_next` on the first lead; mark it now so the customer has the URL before that: `oltia pages set /thank-you --conversion lead` (MCP `update_pages` with `conversion: "lead"`). `oltia conversions pages` (MCP `get_conversion_pages`) gives the full URL to paste in Google Ads or Meta as a URL-based conversion, and the customer sees it in the site panel.

**Without leaving the page** (a popup, an inline box), send it with `fetch` and show the thank-you message in place:

```js
const res = await fetch("/_oltia/forms/newsletter", { method: "POST", headers: { accept: "application/json" }, body: new FormData(form) });
const out = await res.json();   // { ok: true } or { error: { code, message } }
```

Popups, triggers and offer bars around the form: skill `oltia-conversion`.
A quiz that ends in a lead (questions, score, result): skill `oltia-quiz`.
The e-mail the form promises (material, confirmation, event reminders) through the customer's own provider, and the `_optin` checkbox that copies a lead to their list: skill `oltia-email`. The whole funnel around the form: skill `oltia-funnels`.

## 3. When a submission is refused

The visitor sees a short page (or your `fetch` gets the code). Fix the form, not the visitor:

| code | cause |
|---|---|
| `field_not_allowed` | a field named like a password, card, CVV or PIN: rename or remove it |
| `files_not_accepted` | a file input: remove it (send a link or WhatsApp instead) |
| `too_many_fields`, `field_too_long`, `too_large` | more than 40 fields, a value over 5,000 characters, a body over 64 KB |
| `empty_submission` | nothing filled (only `_` fields or blanks) |
| `cross_origin` | posted from another domain: the form must live on this site |
| `rate_limited` | more than 10 submissions a minute from the same address |
| `not_found` | the form name has characters outside a-z, 0-9, `-`, `_` |

## 4. Check on a preview, then publish

1. `oltia preview --local` (in the background), open `http://localhost:4322/` and fill the form once as a visitor would (on a phone-sized window too): validation, the thank-you page and the events are checked there. The local preview accepts the post and keeps nothing.
2. To see the lead itself arrive, upload a preview when the user agrees (`oltia deploy --preview`) and send the form there: within a minute it shows up in `list_form_submissions` (CLI `oltia forms list`) marked `test`. Preview submissions never count against the plan.
3. If a webhook is connected, the customer's tool receives it too, with `test: true`.
4. Show the customer the form and the lead it produced, then `oltia deploy`.

## 5. The customer's leads

| The customer wants… | MCP | CLI |
|---|---|---|
| How many leads, per form, and this month against the plan | `get_forms` | `oltia forms` |
| The latest leads | `list_form_submissions` (`form`, `since`, `test: "exclude"`) | `oltia forms list` |
| A spreadsheet | `export_form_submissions` → a download link valid 15 minutes: **give it to the customer**, do not open it yourself | `oltia forms export` → `leads-<site>-<date>.xlsx` in the folder (`--format csv`, `--form`, `--since`) |
| Each lead in their CRM, Zapier, Make, n8n | `create_webhook_endpoint { url, events: ["form.submitted"] }` (add `projectId` for one site's leads only; a URL already connected: `update_webhook_endpoint` adds the event) | `oltia forms webhook connect <url>` (this site; `--all-sites` for every one) |
| The e-mail with new leads (owners and admins, at most one an hour for all sites) | `update_forms { projectId, notify: "hourly" \| "daily" \| "off" }` (`get_forms` → `email`) | `oltia forms notify hourly\|daily\|off` |
| Stop sending to that URL | `delete_webhook_endpoint { endpointId }` (from `get_forms` → `webhooks.list`), or `update_webhook_endpoint` without `form.submitted` when it gets other events too | `oltia forms webhook disconnect <endpointId>` |
| The webhook secret was lost or leaked | `get_webhook_secret_link { endpointId }`: give the customer the link, they create a new one there (the old one keeps working 24 h) | — |
| Leads stopped arriving at the URL | `list_webhook_deliveries { endpointId, status: "failed" }` (`lastError`), fix the receiver, `send_webhook_test_event`, then `set_webhook_endpoint_active { active: true }` if Oltia turned it off | — |

Leads are personal data: show them only to the customer, and do not paste a whole list into a chat when a spreadsheet does the job.

**Webhook.** Every lead of every site of the account (or of one site, with `projectId`) is POSTed to the https URL as JSON. The URL must be public (no localhost or private network). A failed delivery is retried, 8 attempts over about 45 hours; a URL that keeps failing for a day is turned off (`list_webhook_endpoints` → `disabledReason: "failing"`). Deliveries are kept 30 days.

```json
{ "event": "form.submitted",
  "data": { "submissionId": "…", "projectId": "…", "site": "acme", "form": "contact",
            "fields": { "name": "Ana", "whatsapp": "11 99999-0000" }, "page": "/?utm_source=ig",
            "utm": { "source": "ig" }, "clickIds": { "fbclid": "…" }, "optIn": false,
            "test": false, "receivedAt": "2026-12-18T15:18:26.919Z" },
  "occurredAt": "…" }
```

A quiz lead also carries `quiz: { score, result }`. The signing secret never passes through the chat: `create_webhook_endpoint` answers `secretUrl`, the page where the customer creates it and sees it **once** (a URL already connected is refused: it keeps its own secret; the CLI prints the secret once). It goes in the customer's receiver configuration, never in the site. A receiver that wants to be sure the call came from Oltia computes the hex HMAC-SHA256 of `` `${x-webhook-timestamp}.${rawBody}` `` with the secret and accepts the call when `x-webhook-signature` has a matching `v1=<hex>` value: the header may list several (`v1=<new>,v1=<old>`) for 24 hours after a new secret is created. It also refuses timestamps older than 5 minutes. Zapier, Make and n8n "catch hook" URLs work as they are. Filter by `data.site` and `data.form` when the account has several sites.

**Plan limit.** The plan includes a number of leads per month (`get_forms` → `usage`). Past it, leads are still stored and exportable but not sent to the webhook until the next month or a bigger plan. Tell the customer when `usage.month` gets close to `usage.limit`.

## 6. Privacy (LGPD)

- Oltia stores the leads on the customer's behalf and deletes them after one year. The site's privacy policy (`/privacy`) must say which data the form collects, what for, and that it is stored by Oltia as the processor. Offer to write or update it.
- **A person asks to have their data deleted:** confirm with the customer, then `delete_form_submissions { projectId, match: "<their e-mail or phone>" }` (CLI `oltia forms delete --match ana@example.com --yes`). It removes every lead with a field equal to that value, any case. Other ways: `ids`, or `all: true` (optionally with `form`). Deleting cannot be undone, and leads already sent to a webhook or exported must be deleted there too: tell the customer.
- Collect only what is needed, and never pre-check a marketing consent box.
