---
name: oltia-conversion
description: Add conversion elements to an Oltia site — popups (exit intent, scroll, time), a top or bottom offer bar, a campaign banner with start and end dates, a lead capture form whose leads Oltia keeps (export to Excel, webhook), a coupon shown or applied to the payment link, a coupon by campaign (UTM), a headline per ad (personalization by utm/device/country), a sticky WhatsApp or buy button — measured with Oltia analytics and testable with A/B tests. Use when the user mentions popup, pop-up, "quando o visitante sair", exit intent, gatilho, barra de oferta, banner de campanha, Black Friday, cupom, desconto, captura de lead, "pegar e-mail", urgência, escassez, "formulário", "leads", "exportar leads", "planilha de leads", "título por anúncio", personalização or wants a page to convert more.
---

# Conversion elements on Oltia

You write these elements into the customer's Astro site yourself: they are small components and a little client-side script, not an Oltia feature. Oltia gives you the measurement (`oltia-analytics`), the A/B tests (`oltia-ab-testing`) and the consent banner. This skill gives you the pattern so every site behaves well. **Each element ships in a normal deploy.**

> A page built only to sell or capture leads starts from the `landing` starter (`oltia template landing`): its hero, offer (`begin_checkout`), lead form, floating WhatsApp button (`contact`, hidden while the cookie banner shows) and `data-oltia-ab` slots already follow this skill. Add popups and bars on top of it only with a reason.

**Names in English:** URLs, page paths, slugs and form/field names are in English by default; use Portuguese ones only when the user explicitly asks. The page copy follows the audience: if the language of the site's content is not clear, ask the user once.

## 1. Agree before building (ask, do not assume)

- **What does the customer want the visitor to do?** Leave an e-mail, talk on WhatsApp, buy with a coupon, sign up for a launch. One element, one action.
- **Who sees it, where and when?** Which pages, which campaign (`utm_source`/`utm_campaign`), first visit only or returning visitors, which dates.
- **How will they know it worked?** The event it sends (section 6). If the site has no analytics, offer `oltia-analytics` first.

Suggest **one** element at a time. A page with a bar, a popup and a sticky button all fighting for attention converts worse than one of them.

## 2. Rules every element follows

- **Show with a limit.** Store when the visitor saw or closed it in `localStorage` (key `oltia_cv_<id>`) and respect it: once per session for a popup, then not again for 7 days after a close, never again after the visitor converted. Without this the popup shows on every page and the visitor leaves.
- **Never on top of the cookie banner.** While Oltia's banner (`.oltia-consent`) is on the page, wait. Check again when it is gone.
- **No exit intent on phones.** There is no mouse leaving the window. On mobile use scroll depth (50–70%), time on page (30–45 s) or nothing. Never hijack the back button.
- **Never in the first seconds, never covering the content the visitor came for.** On mobile a popup is a bottom sheet that leaves the page readable, not a full screen. Google penalizes intrusive interstitials on mobile.
- **Accessible.** `role="dialog"`, `aria-modal="true"`, an `aria-labelledby` title, focus moves into it and back on close, `Esc` closes, a visible close button with `aria-label="Fechar"`, clicking outside closes.
- **Light.** Plain HTML/CSS and a few lines of inline script in an Astro component. No popup libraries, no third-party widget scripts.
- **Honest.** No fake countdown that restarts on reload, no "só restam 3" that is not true, no "não, eu não quero economizar" on the close button, no pre-checked consent box. A countdown only counts to a real end date that is the same for everybody. Fake scarcity and fake deadlines break the Código de Defesa do Consumidor and Oltia's abuse policy: refuse them even if asked, and offer the honest version.

## 3. Triggers

One small script, loaded on the pages the element belongs to. The element opens on the **first** trigger that fires, and only if the limit in `localStorage` allows it.

```html
<script is:inline>
(() => {
  const id = "lead_popup", key = "oltia_cv_" + id, el = document.getElementById(id);
  const seen = JSON.parse(localStorage.getItem(key) || "{}");
  if (!el || seen.converted || (seen.closedAt && Date.now() - seen.closedAt < 7 * 864e5) || sessionStorage.getItem(key)) return;
  const mobile = matchMedia("(pointer: coarse)").matches;
  let done = false;
  const open = () => {
    if (done) return;
    if (document.querySelector(".oltia-consent")) return setTimeout(open, 2000);   // wait for the cookie banner
    done = true; sessionStorage.setItem(key, "1");
    el.showModal();
    (window.oltiaq = window.oltiaq || []).push(["track", "popup_view", { popup: id }]);
  };
  if (!mobile) document.addEventListener("mouseout", (e) => { if (!e.relatedTarget && e.clientY <= 0) open(); });
  setTimeout(open, (mobile ? 40 : 60) * 1000);
  addEventListener("scroll", () => { if (scrollY + innerHeight > document.body.scrollHeight * 0.6) open(); }, { passive: true });
  el.addEventListener("close", () => {
    if (el.returnValue === "converted") return;
    localStorage.setItem(key, JSON.stringify({ closedAt: Date.now() }));
    (window.oltiaq = window.oltiaq || []).push(["track", "popup_close", { popup: id }]);
  });
})();
</script>
```

Use a native `<dialog>` (it handles focus, `Esc` and the top layer). Close on a click on the backdrop. On conversion, `localStorage.setItem(key, '{"converted":true}')` and close with `el.close("converted")`. For "returning visitors only", keep a visit count in `localStorage`. For "only from this campaign", read the UTM (section 5).

## 4. The elements

- **Popup:** a title that states the benefit, one line, one field or one button, the close button. Exit intent on desktop, scroll or time on mobile.
- **Offer bar (top or bottom):** one line plus a link, closable, remembered for 7 days after closing. On mobile, put it at the top: a bottom bar covers the WhatsApp button.
- **Campaign with dates (Black Friday, launch):** put the start and end in the component (`start`/`end` in UTC, shown in `America/Sao_Paulo`) and hide it outside the window in the browser, so it switches on and off by itself without a deploy on the day. Deploy it before the start. After the end, remove it at the next deploy.
- **Real countdown:** counts to the campaign's `end`, the same for everybody. When it reaches zero, hide the offer. Never a per-visitor timer.
- **Sticky button (WhatsApp, buy):** one at a time, bottom corner, never covering the content or the cookie banner. Mark it (section 6).
- **Inline form (end of a post, middle of a sales page):** often converts better than a popup and annoys nobody. Try it first on blogs.

## 5. Coupons and campaigns

> A whole coupon campaign (Black Friday, a flash sale, a welcome coupon, one coupon per influencer or per ad, a VIP list, refer a friend) starts from a ready preset: skill `oltia-campaigns`, `oltia campaign list`. This section is the pattern underneath.

Oltia has no checkout. The coupon lives in the customer's payment tool (Hotmart, Kiwify, Eduzz, Stripe Payment Links, Mercado Pago…) and **the customer creates it there**. Never invent a coupon code.

- **Show the code** in the bar or popup with a "Copiar" button (`navigator.clipboard.writeText`).
- **Apply it in the link** when the payment tool accepts a coupon parameter in the URL. Ask the customer or check the tool's own docs for the exact parameter. Do not guess it.
- **Coupon by campaign:** on landing, read `utm_source`/`utm_campaign`/`coupon` from `location.search`, store it in `sessionStorage`, and rewrite the payment links (`a[data-oltia-event="begin_checkout"]`) on every page of the visit. Keep the mapping (campaign → code) in the site's code. The coupon is not a secret: anything in the page can be read.

### Campaign pages with dates and short links (no deploy)

- **A page that exists only during the campaign** (Black Friday, cart opening, a webinar replay): build it as a normal page, then give it a window: `oltia pages set /black-friday --from 2026-11-27T00:00:00-03:00 --until 2026-11-30T00:00:00-03:00 --outside page:/em-breve` (MCP `update_pages`). The edge checks the window on every request, so it opens and closes on the second even if nobody is online; outside it the page answers `404` (default), `redirect:/path` or `page:/build-page` (a "coming soon" or "campaign over" page at the same URL). Closed pages leave the sitemap. Check it on a preview with `?oltia_now=2026-11-27T03:00:00Z`. Always write times with the `-03:00` offset (Brasília) or in UTC. For a banner inside a page, the date check in section 3 still applies.
- **Short links** for the bio, ads, QR codes and printed material: `oltia redirects add /wpp "https://wa.me/5511999999999?text=Oi" --utm-source instagram --utm-medium bio` (MCP `update_redirects`); `/promo` → the current offer page, changed later with no reprint. External destinations default to 302 (temporary, safe to change); the visitor's `utm_*`/`gclid` go along unless `--no-keep-query`. Never on the URL of a running A/B test (refused).

## 5b. A headline per ad (personalization)

When the customer runs several ads (a Google campaign about price, an Instagram one about speed), the page can show each visitor the headline that matches the ad they clicked, with no extra page and no deploy. Oltia applies it at the edge, before the page leaves, by the ad's `utm_source`/`utm_medium`/`utm_campaign`, the device or the country; the campaign follows the visitor through the session.

1. Mark what may change, like an A/B test: `<h1 data-oltia-ab="hero_title">`, `<a data-oltia-ab="hero_cta" href="/quote">`.
2. Save one rule per ad (the first that matches wins; everyone else sees the page as built):
```json
[{ "key": "google_price", "path": "/", "audience": { "utmSource": ["google"], "utmCampaign": ["price"] },
   "changes": [{ "target": "hero_title", "op": "text", "value": "Orçamento em 24 h, sem compromisso" }] },
 { "key": "insta_fast", "path": "/", "audience": { "utmSource": ["instagram"] },
   "changes": [{ "target": "hero_title", "op": "text", "value": "Pronto em 3 dias" }, { "target": "hero_cta", "op": "attr", "name": "href", "value": "https://wa.me/5511999999999" }] }]
```
`oltia personalize save --file regras.json` (MCP `update_personalization`), `oltia personalize show|pause|resume|order|remove`.
3. Check: `/?oltia_personalize=google_preco` shows that version; `/?utm_source=google&utm_campaign=preco` shows what that visitor gets.
4. Keep the ad's promise word for word, and keep the rest of the page honest (same rules as section 2).

It measures nothing by itself: every analytics event of the page carries `personalization=<key>`, so compare leads per rule in GA4/PostHog. **A page is either A/B tested or personalized**, never both (Oltia refuses the second save): to learn which headline converts better, run an A/B test with the same audience (`oltia-ab-testing`), then personalize with the winner.

## 6. Measure

Every element sends events through Oltia's runtime, so they reach every provider the customer picked:

| Event | When |
|---|---|
| `popup_view` / `popup_close` | from the script (section 3); custom names, so **enable them**: `oltia analytics set --enable popup_view,popup_close` |
| `generate_lead` / `newsletter_signup` | `data-oltia-event` on the `<form>` (fires on submit) |
| `begin_checkout` | `data-oltia-event` on the payment link, with `data-oltia-value` and `data-oltia-currency="BRL"` |
| `contact` | `data-oltia-event="contact" data-oltia-method="whatsapp"` on the sticky WhatsApp button |

Add `data-oltia-popup="lead_popup"` (or `-placement="bar"`) to the converting element so the customer can see which element brought the lead. Unsure which version converts more (a popup or an inline form, offer A or B)? Mark the element with a `data-oltia-ab` slot and run a test (`oltia-ab-testing`).

## 7. Lead forms

Oltia stores every form posted to `/_oltia/forms/<name>` on the site: no backend or form service. How to build the form, read and export the leads, send them to a CRM by webhook and erase a person's data: skill `oltia-forms`. Inside a popup, send it with `fetch` and `accept: application/json` (`{ ok: true }`), then mark the popup converted (section 3) and thank the visitor in place.

## 8. Check, then publish

1. `oltia preview --local` (in the background), open `http://localhost:4322/`, clear `localStorage`, and go through it: the trigger fires once, does not fire again after closing, waits for the cookie banner, works by keyboard, looks right on a phone-sized window.
2. In the console, `window.oltia.events` shows `popup_view`, `popup_close` and the conversion event. The local preview accepts a form post and keeps nothing; to see the lead arrive, send the form once on an uploaded preview (`oltia deploy --preview`, when the user agrees): it shows up within a minute in `list_form_submissions` marked `test` (and at the webhook, if connected).
3. Show the customer the preview, then `oltia deploy`.
