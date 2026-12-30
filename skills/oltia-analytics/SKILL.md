---
name: oltia-analytics
description: Add, explain, change or remove analytics and ad tags on the user's Oltia site — Google Analytics 4, Google Tag Manager, Umami, Plausible, PostHog, Meta Pixel, Microsoft Clarity, and the ad platforms (Google Ads, Microsoft/Bing Ads, TikTok, LinkedIn, Pinterest, Snapchat, X, Reddit, ChatGPT Ads) — plus which visitor actions to track (clicks, WhatsApp, forms, leads, scroll, downloads, blog reads), the cookie consent banner (LGPD) and checking that events arrive. Also server-side conversions (Meta, GA4 and every ad platform's conversions API) so leads count even when the browser blocks the pixel. Use when the user mentions analytics, metrics, visits, tracking, pixel, tag, conversions, CAPI, API de conversões, Google Ads, remarketing, conversões otimizadas, TikTok Ads, LinkedIn Ads, anúncios no ChatGPT, "o pixel não conta os leads", gestor de tráfego, GA, Tag Manager, heatmaps, cookie banner, or asks "how many people visit my site".
---

# Analytics on Oltia

Everything here is **optional**. A site starts with no analytics; nothing is added until the user chooses it. Oltia applies the choice at the edge: no rebuild and no deploy, the live site picks it up within seconds. Oltia never sees visitor data: the visitor's browser talks straight to the providers the user picked, and the user reads the numbers in that provider's own dashboard.

Tools: MCP `get_analytics` / `update_analytics`, or the CLI `oltia analytics show|set` in the linked folder. Both return the current config and `get_analytics` also returns the catalog.

**Names in English:** URLs, page paths, slugs and form/field names are in English by default; use Portuguese ones only when the user explicitly asks. The page copy follows the audience: if the language of the site's content is not clear, ask the user once.

## 1. Explain before configuring

Most users don't know these tools. Before asking for IDs, explain in plain words, in the user's language, and ask what they want to learn from the site. Short version:

- **Analytics** counts visits and shows where people come from and what they do. The data stays with the tool the user picks, in an account that is theirs.
- **Events** are actions worth counting: a click on WhatsApp, a submitted form, someone reading a post to the end. Oltia detects most of them on its own; a few need a small marker on a button.
- **Consent (LGPD):** tools that use cookies only load after the visitor clicks "Aceitar" on a banner that Oltia shows. Tools without cookies (Umami, Plausible) can count right away.

Then suggest a provider by goal (read [providers.md](providers.md) for details and where to find each ID):

| The user wants… | Suggest |
|---|---|
| "Just know how many visits and from where", simple and private | **Umami** or **Plausible** (no cookies, no banner needed if alone) |
| The free market standard, Google Ads integration | **Google Analytics 4** |
| To run ads on Instagram/Facebook and measure sales or leads | **Meta Pixel** (often together with GA4) |
| To see where people click and watch session recordings, free | **Microsoft Clarity** |
| Funnels, retention, a product or SaaS page | **PostHog** |
| Their agency manages tags themselves | **Google Tag Manager** (and nothing else that GTM already loads) |
| Runs ads on Google, Bing, TikTok, LinkedIn, Pinterest, Snapchat, X, Reddit or ChatGPT | That platform's tag (section 7) |

Combining is fine (e.g. Umami + Meta Pixel). Warn about two things: GA4 directly **and** a GA4 tag inside GTM counts every visit twice, so pick one; and each extra provider adds weight to the page, so don't add tools nobody will look at.

The user must create the account at the provider (Oltia doesn't create it) and give you the ID. Never invent or guess an ID.

## 2. Choose the events

Show the catalog from `get_analytics` (`catalog.events`) as a short list in the user's language, grouped:

- **Automatic** (no change to the site): scroll depth, 30 s engaged, outbound links, downloads, e-mail/phone/**WhatsApp** clicks, social links, form start/submit, site search, video play/complete, 404 page, blog post viewed/read to the end.
- **Marked on the site** (you add one attribute): `cta_click`, `generate_lead`, `contact`, `sign_up`, `newsletter_signup`, `schedule`, `begin_checkout` (external payment link), `share`.

Defaults are on for the useful ones (`form_start` and `video_complete` are off). Ask the user if any should be off, or if they need a custom one (snake_case, e.g. `menu_download`). Form events never carry what the visitor typed.

## 3. Configure

```bash
oltia analytics set --umami 6f1c…-uuid --meta-pixel 1234567890 --policy-url /privacy
oltia analytics set --disable page_engaged,scroll_depth --enable form_start
oltia analytics set --remove clarity
```
MCP: `update_analytics {projectId, providers: {umami: {websiteId}, metaPixel: {pixelId}}, consent: {policyUrl: "/privacy"}, confirm: true}`. A provider is set as a whole object or removed with `null`; `events` replaces the list, `enable`/`disable` toggle names.

Consent (`consent.mode`):
- `banner` (default): Oltia's banner, in the page language (pt/en/es). Optional `text`, `acceptLabel`, `rejectLabel`, `policyUrl`. The banner only appears when at least one provider uses cookies.
- `custom`: the site already has its own banner; wire its buttons to `window.oltia.consent.grant()` / `deny()`. A banner with one switch per category calls `window.oltia.consent.set({ analytics: true, marketing: false })`: analytics covers GA4, Umami, Plausible, PostHog and Clarity; marketing covers the ad platforms and Tag Manager. If the banner may answer before Oltia's script loads, use `(window.oltiaq = window.oltiaq || []).push(["consent", { analytics: true, marketing: false }])`. With only one category allowed, leads are not sent to the server-side conversions.
- `none`: everything loads at once. Only if the user takes responsibility (e.g. no visitors from Brazil or Europe). Say so explicitly.

If the site has no privacy policy page, offer to create one (`/privacy`) listing the tools chosen, and set `policyUrl`.

## 4. Mark the site (declarative events)

Add attributes in the Astro source; extra `data-oltia-*` attributes become event properties:

```html
<a href="https://wa.me/5511999999999" data-oltia-event="contact" data-oltia-method="whatsapp">Fale conosco</a>
<a class="btn" href="/quote" data-oltia-event="cta_click" data-oltia-label="hero">Pedir orçamento</a>
<form data-oltia-event="generate_lead" data-oltia-form="quote">…</form>   <!-- fires on submit -->
<a href="https://pay.hotmart.com/…" data-oltia-event="begin_checkout" data-oltia-value="197" data-oltia-currency="BRL">Comprar</a>
<button type="button" data-oltia-consent-open>Preferências de cookies</button>  <!-- footer: reopens the banner -->
```
From script: `(window.oltiaq = window.oltiaq || []).push(["track", "share", { method: "copy_link" }])` works before and after the runtime loads. Only enabled event names are sent.

WhatsApp, e-mail, phone, downloads and outbound links are already automatic: mark them only when they are also a conversion (`contact`, `generate_lead`, `begin_checkout`). A marked link counts **once**, as the event you named: the automatic `whatsapp_click`/`outbound_click` is not sent for that click, so Meta never gets two `Contact`s. `data-oltia-value="197"` is sent as the number 197 (GA4 and Meta need a number for value-based conversions); add `data-oltia-currency="BRL"` with it.

## 5. Check, then publish

1. After `analytics set`, `oltia preview --local` (in the background) and open `http://localhost:4322/`: a preview, local or uploaded, runs the analytics in log-only mode, no provider loads, events are only logged. (With an uploaded preview, `oltia deploy --preview` when the user asked for one, `oltia doctor --preview` also confirms it loads Oltia's runtime.)
2. In the browser console, click around and read `window.oltia.events` (or watch the `[oltia analytics]` lines). The banner shows there too, so the user can see it.
3. On the live site, `?oltia_debug=1` does the same without sending anything.
4. `oltia deploy` to publish the markup. The provider settings themselves never need a deploy.
5. Run `oltia doctor`: its `analytics` check opens the live site and confirms the providers load. A `fail` there is on Oltia's side (redeploying does not fix it): tell the user.
6. Tell the user where to see the data (each provider's real-time view) and that it can take a few minutes to show up.

## 6. Server-side conversions (Meta Conversions API, GA4 Measurement Protocol)

**What it is.** When a visitor sends a site form, Oltia also sends that lead from its server to Meta (`Lead`) and to GA4 (`generate_lead`). Ad blockers, iOS and closed tabs stop many browser pixels; the server event still arrives, so Meta's ads optimize for real leads and GA4/Google Ads see them. It is the same lead, not a second one: the browser event and the server event share one `event_id` and Meta counts it once; for GA4 (which cannot deduplicate) Oltia sends only the leads the browser could not.

**When to offer it.** The user (or their **gestor de tráfego**, the person running the ads) runs paid traffic on Meta or Google and captures leads with an Oltia form. Not useful without ads, without a form, or for WhatsApp-only sites.

**What it sends.** Only with the consent the site recorded (the cookie banner's choice goes with the form), never for a preview test, never past the plan's monthly leads. With `consent.mode: "none"` there is no banner choice: Oltia treats consent as given and sends, and the customer answers for having obtained it (say so before setting `none`). E-mail, phone and name go **SHA-256 hashed** (each platform's rule); nothing else the visitor typed. Plus the ad click ids and the cookies the pixels set (`_fbp`, `_fbc`, GA client id, `_ttp`, `_scid`…), the page and the browser's user agent; the visitor's IP address goes, only with consent, to the platforms that match by it (Meta, TikTok, Pinterest, Snapchat, X, Microsoft, ChatGPT ads, LinkedIn IPv4 only, Reddit hashed; never GA4), and Oltia never stores it. Mention this in the site's privacy policy (`/privacy`): "enviamos os dados do formulário, com e-mail e telefone criptografados (hash), à Meta e ao Google para medir nossos anúncios, com o seu consentimento".

**What to ask for** (the gestor de tráfego usually has it):
- Meta: the **Pixel (dataset) id** (already in `update_analytics providers.metaPixel`) and a **Conversions API access token**: Events Manager → the Pixel → Settings → Conversions API → *Generate access token*.
- GA4: the **measurement id** (`G-…`, already in analytics) and a **Measurement Protocol API secret**: GA4 Admin → Data streams → the web stream → *Measurement Protocol API secrets* → Create.

**Secrets never go in the chat if you can avoid it.** Have the user put it in an environment variable (or pipe it in); the CLI never shows it again. `--stdin` reads a pipe only: on a terminal, or with nothing piped for 5 s, it stops with `stdin_not_piped`/`stdin_timeout` instead of waiting:
```bash
oltia conversions secret ga4 apiSecret --from-env GA4_SECRET
printf %s "$META_TOKEN" | oltia conversions secret meta accessToken --stdin
oltia conversions set --enable meta,ga4 --forms contact,quote   # only these forms count as a lead
oltia conversions show                                  # ready? what is missing? last 30 days sent/failed/skipped
```
MCP: `get_key_link {projectId, group: "conversions", provider: "meta"}` (give the user the link: they enter the token there; never ask for a key in the chat), `update_conversions {projectId, providers: {meta: {enabled: true}, ga4: {enabled: true}}}`, `get_conversions`. Oltia stores secrets encrypted and never returns them: you will only ever see `configured: true` and the last 4 characters. If you lose one, the user generates a new one.

**Mark the form** with `data-oltia-event="generate_lead"` (section 4) and post it to `/_oltia/forms/<name>` (`oltia-forms`): that is what makes the browser event and the server event share the id. A form sent with `fetch()` merges `window.oltia.lead("generate_lead")` (it fires the event and returns the fields) into its JSON body.

**Test before real visitors.** In Events Manager → the Pixel → *Test events*, copy the `TEST…` code, then `oltia conversions test --test-code TEST12345` (MCP `test_conversions`): a synthetic lead shows up there within seconds; GA4 is checked against Google's validation server. To watch real leads from a test device, `oltia conversions set --meta-test-code TEST12345`, send the form from the live site (not a preview: previews never send), check Test events, then `--meta-test-code none`. Each lead's outcome is in `list_form_submissions` → `conversions` (`sent`, `failed`, `skipped` with the reason: `no_consent`, `browser_sent`, `test`…).

## 7. Ad platforms (Google Ads, Microsoft, TikTok, LinkedIn, Pinterest, Snapchat, X, Reddit, ChatGPT Ads)

Each platform is one more provider in `update_analytics` (browser tag, loaded only after consent) and, where the platform has a conversions API, one more provider in `update_conversions` (the lead from the server, same `event_id`, so the platform counts it once). The site's events go out already translated to each platform's names (`generate_lead` → TikTok `SubmitForm`, Pinterest `lead`, Reddit `Lead`, ChatGPT `lead_created`…). Google Ads, LinkedIn and X count only the events you map to a conversion. What to ask the **gestor de tráfego** and where they find it: [ad-platforms.md](ad-platforms.md).

```bash
oltia analytics set --google-ads AW-123456789 --tiktok CABCDEFGHIJ1234567 \
  --json '{"providers":{"googleAds":{"conversionId":"AW-123456789","conversions":[{"event":"generate_lead","label":"AbC-D_efG"}],"enhancedConversions":true}}}'
oltia conversions secret tiktok accessToken --from-env TIKTOK_TOKEN
oltia conversions set --enable tiktok,pinterest --pinterest-account 549755885175
oltia conversions test --provider tiktok --test-code TEST12345
```

**When server-side helps:** paid traffic on that platform **and** an Oltia form. It recovers leads the pixel lost (ad blockers, iOS, closed tabs) and feeds the platform's optimization. Not useful without ads or a form.

**Google Ads has no server-side here** (it needs an OAuth app per advertiser). Offer instead: (1) **enhanced conversions** (`googleAds.enhancedConversions: true`, also switched on in the conversion action in Google Ads): after consent, the form's e-mail/phone/name go SHA-256 hashed with the conversion; and (2) **offline import**: every lead keeps its `gclid`/`gbraid`/`wbraid` (also `msclkid`, `ttclid`, `li_fat_id`…), in the `form.submitted` webhook and in the Excel export (`export_form_submissions`), one column each; the gestor uploads them as offline conversions in Google Ads (Goals → Conversions → Uploads) when the lead closes.

**Experimental:** `get_conversions` marks TikTok and Reddit server-side as `experimental` (their reference could not be fully checked): always run `test_conversions` for them and check the platform's events screen before relying on it.

## Errors

| code | meaning |
|---|---|
| `validation_error` | an ID in the wrong format (`issues` names the field): ask the user to copy it again |
| `project_suspended` | the site is suspended; nothing can change |
| `not_found` | wrong `projectId` |
| `forbidden_scope` | the key lacks `projects:write`: ask the user for a new key (`oltia-onboarding`) |

## What Oltia does not do

It does not create provider accounts, read the metrics back for you, or store visitor data (the leads of site forms are the one exception, see `oltia-forms`). To answer "how many visits did I get", send the user to the provider's dashboard.

## What Oltia already counts, with no setup

Every live site has its own numbers without a cookie or a banner: unique visitors per day, visits, sources, ad networks, campaigns, pages, goals, leads and sales. Read them with `oltia audience` (MCP `get_site_audience`) before suggesting an external tool, and suggest one when the customer needs people followed across days, funnels per person or recordings.

`oltia analytics set --reading on` adds Oltia's reading measurement (page really opened, reading time, scroll, speed, link clicks), still with no cookie. Mark a button to count it with `data-oltia-click="<name>"`. It costs a few requests per page view of the plan's limit.

The account's owners and admins get the week by e-mail on Mondays and a notice when something is out of the ordinary; `oltia traffic-email off` stops it for a site.

"People" means likely people: a robot posing as a browser can pass. When the countries look odd for the business (Singapore or the Netherlands for a shop in Brazil), read `providers` in `oltia audience`: a hosting company there is a robot. Show it to the customer and, with their yes, leave it out with `oltia analytics ignore AS47583`. Suggest `oltia analytics ignore me` once, run on the customer's own machine, so their visits do not count (not from a cloud sandbox: `me` would be the sandbox). It holds from then on; what was counted stays.
