---
name: oltia-email
description: Send the e-mails a site's form promises — confirmation, the lead magnet (e-book, aula, material), the quiz result, "recebemos sua aplicação", webinar/live reminders (24 h, 1 h, começou, replay) — through the customer's OWN e-mail provider (Resend, Postmark, Brevo, SendGrid, Mailgun), and copy leads who opted in to their list (Resend, Brevo, Mailchimp, SendGrid, Mailgun). Covers creating the provider key, verifying the sending domain (SPF, DKIM, DMARC) and testing. Use when the user mentions e-mail de confirmação, entregar material por e-mail, lembrete do webinar, e-mail automático do formulário, Resend, Brevo, Mailchimp, lista de e-mail, SPF/DKIM/DMARC. Never campaigns.
---

# Funnel e-mail through the customer's own provider

Oltia sends **only what the lead asked for, one person at a time, through the customer's provider** (their key, their domain, their cost and reputation). It never sends campaigns, newsletters, launch announcements or nurture sequences: those live in the customer's e-mail tool, which you can drive through that tool's own API or MCP.

| Oltia sends (update_email) | Not Oltia (the customer's e-mail tool) |
|---|---|
| Right after the form: confirmation, the promised material, the quiz result, "application received" | Newsletter, "carrinho aberto" to the list, promotions |
| At a set instant (`at`), to who signed up before it: event reminders 24 h / 1 h / "começou", the replay | Nurture sequences (D+1, D+3…), "last chance", abandoned cart |
| At most 5 messages per form; `at` at most 90 days ahead | Anything to people who did not fill that form |

**Names in English:** URLs, page paths, slugs and form/field names are in English by default; use Portuguese ones only when the user explicitly asks. The page copy follows the audience: if the language of the site's content is not clear, ask the user once.

## 1. Pick the provider with the customer

Ask if they already use one. If not:
- **Brevo**: popular in Brazil, sends and holds the list (contacts), free tier to start.
- **Resend**: simplest API, sends and holds contacts (segments).
- **Postmark**: best deliverability for transactional mail; no contact lists (pair with Brevo/Mailchimp for the list).
- **Mailchimp**: only receives contacts here (it sends their campaigns, not the funnel e-mail).
- SendGrid and Mailgun also work. Amazon SES is not supported yet.

`oltia email` (or `get_email`) lists each provider's `keyHelp` (where to create the key) and `dnsHelp` (records to add).

## 2. Verify the sending domain (the step people skip)

Without it the provider refuses to send or Gmail sends to spam.
1. In the provider: add a **subdomain** of the customer's domain for sending, e.g. `mail.seusite.com.br` (keeps the funnel's reputation apart from the company mailbox).
2. The provider shows DNS records (SPF/MX, DKIM, sometimes a return-path CNAME). The customer adds them where their DNS is hosted (`check_domain` says who hosts it). On Cloudflare they must be **DNS only** (grey cloud).
3. Add **DMARC** if there is none: TXT at `_dmarc.seusite.com.br` with `v=DMARC1; p=none;` (Gmail and Yahoo require it).
4. Wait for the provider to show the domain as verified. If you have the provider's API or MCP, you may check it there.

## 3. Store the key (never in the chat if avoidable)

```bash
printf %s "$RESEND_API_KEY" | oltia email secret resend --stdin   # or --from-env RESEND_API_KEY
```
The key is encrypted and never shown again (last 4 characters only). Over MCP only: `get_key_link {projectId, group: "email", provider}`, and give the customer the link: they enter the key there. Never ask for a key in the chat.

## 4. Sender and messages

```bash
oltia email sender --provider resend --from contact@mail.seusite.com.br --name "Ana da Acme" --reply-to ana@seusite.com.br
oltia email save --file emails.json
```

```json
[
  { "key": "material", "form": "ebook", "subject": "{{first_name|Oi}}, seu e-book chegou",
    "body": "Oi {{first_name|tudo bem}}!\n\nAqui está o e-book: [baixar o PDF](https://seusite.com.br/ebook.pdf)\n\nQualquer dúvida, é só responder este e-mail." },
  { "key": "reminder-24h", "form": "webinar", "at": "2027-01-14T20:00:00-03:00",
    "subject": "Amanhã às 20h: sua aula", "body": "Oi {{first_name}}, a aula é amanhã às 20h.\n\nLink da sala: https://seusite.com.br/class" },
  { "key": "reminder-1h", "form": "webinar", "at": "2027-01-15T19:00:00-03:00", "subject": "Começa em 1 hora", "body": "…" }
]
```
- **Oltia lays out text and at most one image; the links are the customer's.** `image: { "src": "https://…", "alt": "…" }` goes on top (use the site's own image: `prepare_image_upload`, then `https://<site address>/_oltia/media/<name>`). A paragraph that is only `[[Baixar o e-book](https://…)]` becomes a button in the site's brand colour (`update_seo brandColor`). No custom HTML.
- **No attachments.** A PDF or material goes as a link the customer provides: put the file in the site (`public/material/ebook.pdf`, keep it out of search with `oltia pages`) or wherever they host it, and link it with a button. Attachments land in spam and cannot be measured.
- **The customer's own design:** if they want a richer layout, they build a template in their provider (Resend Templates, Brevo, SendGrid dynamic template `d-…`, Postmark, Mailgun) and the message points to it: `{ "key": "welcome", "form": "ebook", "template": { "id": "<id>" } }`. Oltia fills it with the lead's variables: every form field by name (non-letters become `_`: `e-mail` → `e_mail`), `first_name` (reserved in Resend: use the field name there, e.g. `nome`), `quiz_result`, `quiz_score`, `site` and `footer` (the "why you got this" line; put it in the template). `subject` is optional and overrides the template's (Postmark always uses the template's). Check with `oltia email test`.
- Body is plain text: a blank line is a paragraph, `[text](https://…)` is a link, bare `https://` links work. `{{field}}` inserts a form field by name; also `{{first_name}}`, `{{quiz_result}}`, `{{quiz_score}}`, `{{site}}`; `{{x|fallback}}` when it is empty. Values the visitor typed are inserted short and without links or addresses (anti-abuse), so never rely on them for a URL.
- Times are instants with the offset (`-03:00` for Brasília). A reminder whose time passed is skipped for new sign-ups; a lead who signs up after it does not get it.
- Every e-mail ends with "Você recebeu este e-mail porque preencheu um formulário em {site}". Write like a person, say who is sending, keep the promise of the page. No fake urgency (see `oltia-conversion`).
- One sign-up per address and form a day: the second gets nothing (prevents someone flooding a stranger's inbox).

## 5. The customer's list (only with consent)

Add an **unticked** checkbox named `_optin` to the form; only leads who tick it are copied to the customer's list:

```html
<label><input type="checkbox" name="_optin" value="1"> Quero receber novidades por e-mail</label>
```
```bash
oltia email contacts --provider brevo --list 7 --form-list quiz=9   # one list per form wins over --list
oltia email contacts --provider mailchimp --list a1b2c3 --double-opt-in
```
Never pre-tick it, never make it required, never hide it (LGPD). Preview leads are never added to a list.

## 6. Test, then check real leads

```bash
oltia email test --message material
```
It sends to **your own account e-mail** with sample answers and answers what the provider said (`unauthorized_403` + "domain not verified" means step 2 is not done) and `domain.dmarc`. Then submit the form on the preview with your own address: the message arrives (preview leads get messages, never a list). Per lead, `oltia forms list` shows `email: { material: sent | failed | skipped (reason) | pending }`. Reasons: `no_email` (no e-mail field: name it `email`), `duplicate_24h`, `past`, `over_limit`, `no_opt_in`, `test`, `removed`, `not_configured`, `http_4xx`, `outcome_unknown` (never resent).
