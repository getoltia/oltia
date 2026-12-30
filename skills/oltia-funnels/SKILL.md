---
name: oltia-funnels
description: Plan and build a sales funnel on Oltia — capture page with lead magnet, low ticket with upsell, launch (semente, interno, perpétuo, CPLs), webinar/aula ao vivo, VSL, quiz funnel, application (high ticket), WhatsApp funnel, challenge (desafio) — with the pages, forms, e-mails, tracking and honest sales tactics each step needs. Use when the user mentions funil, funil de vendas, lançamento, captura, isca digital, low ticket, upsell, webinar, VSL, desafio, aplicação, perpétuo, página de obrigado.
---

# Funnels on Oltia

A funnel is **pages + forms + funnel e-mail + measurement**, all of which Oltia already has. Payment, order bump and one-click upsell belong to the checkout platform (Hotmart, Kiwify, Eduzz, Ticto, Greenn, Mercado Pago, Stripe); broadcasts and nurture belong to the customer's e-mail tool; groups and chats to WhatsApp. Build each step with the skill named in it.

**Names in English:** URLs, page paths, slugs and form/field names are in English by default; use Portuguese ones only when the user explicitly asks. The page copy follows the audience: if the language of the site's content is not clear, ask the user once.

## 1. Ask first

1. **What is sold, at what price, on which checkout?** (decides the funnel below)
2. **Where does the traffic come from?** (ads → `oltia-analytics` pixels + server conversions; influencers → `oltia-influencer`; organic → `oltia-seo`)
3. **What does the visitor get for their contact?** (material, class, diagnosis, result)
4. **Which e-mail provider and list do they use?** (`oltia-email`; none → suggest Brevo)
5. **Is there a real date or limit?** (launch window, class time, spots): only real ones go on the page.

## 2. Pick the funnel

**Start from a ready funnel, never from a blank page.** Oltia keeps a catalog of ready funnels, each with its pages, form, e-mails, dates and measurement already decided. Your job is to help the customer choose one and then adjust it.

1. `oltia funnel list` (MCP `get_funnel_catalog`) with what you already know: `--goal leads|sell|conversation`, `--price <BRL>`, `--traffic cold|warm|hot`, `--live yes|no`, `--video yes|no`, `--business infoproduct|service|local|other`. `missing` lists the questions still worth asking; ask them in one short message.
2. **Show the top two or three of `ranking`, with each one's reasons and cautions in the customer's words, and let them choose.** Never choose for them when two fit. A funnel with `fits: false` failed a hard requirement (no real date, no video, a price far outside its range): say why instead of offering it. If they have no idea, the lead magnet is the safe start.
3. `oltia funnel show <id>` (MCP `get_funnel`): what the chosen funnel holds, the dates it needs and what stays in the customer's other tools. Say this back before building.
4. Pages: a new site starts with `oltia init --name "<site>" --template landing --funnel <id>`; an existing landing project takes `oltia funnel add <id>` (a page you already changed is kept and listed). The funnel's words and dates are in `src/funnel.ts`, the offer in `src/site.ts`: replace every [bracketed] text with the business's real facts.
5. Dates and e-mails: `oltia funnel plan <id> --date eventAt=2027-01-12T20:00:00-03:00 --site-url https://<site> --out funnel-emails.json` computes the reminders from the real date and the instant each dated page opens. Use the same dates in `src/funnel.ts`. `--apply-pages` saves the page rules on the site.
6. **The e-mails come disabled and with [bracketed] text.** Rewrite each one with the customer, show it, set `"enabled": true`, then `oltia email save --file funnel-emails.json` and `oltia email test` (`oltia-email`). Never enable a message that still has a placeholder.
7. Preview, send one real form, walk every page in order on a phone, then publish.

| Customer wants | Ready funnels (`id`) |
|---|---|
| Contacts to sell to later | `lead-magnet` (captura), `quiz`, `whatsapp` |
| The page to sell by itself | `low-ticket` (with an upsell page), `vsl` |
| To sell around a real date | `webinar`, `launch` (lançamento), `challenge` (desafio) |
| A person to close the sale | `application` (high ticket), `quote` (orçamento) |

**The ladder.** Each funnel names the next one (`next`) for when it works: a lead magnet feeds a low ticket or a webinar, which feed an application. Offer one funnel at a time; propose the next only after this one has two weeks of numbers.

**Reference targets** in `get_funnel` (`targets`) are a first goal for you, taken from public reports that vary widely: never show them to visitors and never promise them. After two weeks the site's own numbers are the baseline, and `diagnose` says where to look first when a step is under it.

What each ready funnel holds (when none fits, build one from the same parts):

| Funnel (`id`) | Pages | Form / e-mail on Oltia | Measure |
|---|---|---|---|
| **Captura** (`lead-magnet`) | `/` capture → `/thank-you` (delivery + WhatsApp group) | form `lead`; message right after with the material | `generate_lead`, cost per lead |
| **Quiz** (`quiz`) | `/` quiz → `/thank-you?result=` with the offer per result | `oltia-quiz`, form `quiz`; message with `{{quiz_result}}`; `--form-list` per result if lists differ | leads per result; start/finish in their analytics |
| **WhatsApp** (`whatsapp`) | short page → `wa.me` link with the origin in the message (`oltia-influencer`, slot `whatsapp_link`) | none | WhatsApp clicks (`contact`) |
| **Low ticket, R$ 7–97** (`low-ticket`) | `/` sales page → checkout link → `/upsell` (the checkout's one-click upsell script and buttons) → `/thank-you` | none (receipt and access come from the checkout) | `begin_checkout` on the buy button; the sale in the checkout |
| **VSL** (`vsl`) | `/` with the video on the first screen and the offer below it, always visible → `/thank-you` | none | `video_play`, `cta_click`, `begin_checkout` |
| **Webinar / aula** (`webinar`) | `/` sign-up → `/thank-you` (calendar + group) → `/class` (opens 15 min before) → `/offer` (opens with the class) | form `webinar`; confirmation, then 24 h, 1 h, "começou" and replay, each with `at` | sign-ups; show-up in their analytics |
| **Lançamento** (`launch`) | `/` sign-up → `/thank-you` → `/class-1`…`/class-3` (each opens on its date) → `/sales` (answers only while the cart is open) | form `launch`; confirmation + one notice per class with `at` | leads by UTM, class views, sales page clicks |
| **Desafio, 3 dias** (`challenge`) | `/` sign-up → `/thank-you` → `/day-1`…`/day-3` (each opens on its date) → `/offer` | form `challenge`; confirmation + "o dia N está no ar" with `at` | sign-ups, day pages, offer clicks |
| **Aplicação, high ticket** (`application`) | `/` program and video → `/apply` (qualifying questions) → `/thank-you` with the scheduling link (Calendly etc.) | form `application`; message "recebemos sua aplicação"; webhook to the CRM (`oltia-forms`) | applications, bookings (`schedule`) |
| **Orçamento** (`quote`) | `/` service page with the quote form → `/thank-you` (real answer time, WhatsApp) | form `quote`; message "recebemos seu pedido" | `generate_lead`, `contact` |

Every step: `data-oltia-event` on the CTA (`cta_click`, `generate_lead`, `begin_checkout`, `contact`, `schedule`), UTMs kept through the funnel, `/thank-you` and the upsell page `noindex` (`oltia pages`), checked on a preview before publishing, and the page weight budget for ad traffic (`oltia perf --budget ads`).

**When the funnel sells something, connect the sale** (otherwise it is judged by clicks on "buy", not by money): `oltia purchases` shows the checkouts (Stripe, Hotmart, or any other through the generic webhook via Zapier/Make/n8n) and the steps. The customer copies the checkout's webhook secret (`oltia purchases secret <checkout> --stdin`, never typed in the chat) and registers the address it answers as the checkout's webhook. From then on the site adds a click reference to the checkout links by itself (a link to a checkout it does not know: `data-oltia-checkout="<the checkout's tracking parameter>"`; a checkout opened by script: `window.oltia.checkout(url)`), and `oltia purchases` shows sales and revenue per campaign and per A/B variant. Check with one purchase in the checkout's test mode before sending traffic: it must appear in `oltia purchases list` with `attributedBy: "click"`. Tell the customer the site now keeps each checkout click for 30 days (page, campaign, test variant; no name or e-mail) so their privacy notice mentions it.

**Then the thank-you page after the purchase** (the checkout's own links stay as they are; Oltia creates no checkout). Build `/purchase/thank-you` (never the forms' `/thank-you`: a lead there would count as a sale; sites built before keep `/obrigado-compra`, which still counts) with an element carrying `data-oltia-purchase` (and `data-oltia-value="97.00" data-oltia-currency="BRL" data-oltia-label="<offer>"` when the page sells one price), `noindex`, with what happens next for the buyer (access e-mail, group, receipt from the checkout). Then the customer sets that address as the checkout's page after payment: `oltia purchases` gives the exact address (`thankYouUrl`) and where it goes in each checkout. The page fires the purchase to the site's pixels with the click's reference, the same id as the server Purchase from the webhook, so the networks count it once; the webhook stays the source of truth (it counts even if the buyer closes the tab). Ask the customer before saying it works: one test purchase must show the `purchase` event on the page (`?oltia_debug=1` shows it without sending) and the sale in `oltia purchases list`.

## 3. Sales tactics: what converts and is allowed

Brazilian law (CDC art. 37 misleading ads, a crime under art. 67; art. 49, 7-day withdrawal on online purchases; CONAR) and the Oltia abuse policy. Use:
- **Real social proof:** testimonials from real buyers with their permission; results claims with "resultados variam".
- **Guarantee as it is:** 7 days is the legal minimum, so say "7 dias de garantia" plainly; 15 or 30 days is a real differentiator.
- **Anchoring only with a real price:** "de R$ 997 por R$ 297" only if R$ 997 was actually charged.
- **Real deadlines and bonuses:** a countdown bound to a fixed end date (or a per-lead deadline the checkout enforces); bonuses that exist.
- **FAQ that answers objections** and states price, access period and what is included (omission is also misleading).
- **Exit-intent popup** that closes easily (`oltia-conversion`).

Refuse, and explain why: a timer that restarts on reload, "últimas vagas" without a limit, "X pessoas vendo agora" made up, invented testimonials or prints, a guarantee the checkout does not honor.

## 4. E-mail line

Oltia sends only what the form promised (`oltia-email`): confirmation, material, reminders of a dated event, the replay. "Carrinho aberto" for everyone, nurture, "última chance" and abandoned-cart recovery go in the customer's e-mail tool or checkout; leads who ticked `_optin` are already there.

## 5. Hand-off

Tell the customer, in plain words: the funnel's pages and addresses, what each e-mail says and when it goes, where leads land (`oltia forms`, Excel, webhook), what to check in their ad manager and analytics, and what stays in their checkout and e-mail tool.
