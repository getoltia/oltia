---
name: oltia-campaigns
description: Run coupon campaigns on an Oltia site from ready presets — a seasonal date (Black Friday, Dia das Mães), a flash sale, a first-purchase welcome coupon, one coupon and link per influencer or partner, a coupon per ad, an exit popup, an early access (VIP) list, a refer-a-friend coupon — with the page that opens and closes on the real dates, short links, the coupon shown per traffic source and the e-mails. Several campaigns at once on one site. Use when the user mentions cupom, cupom de desconto, campanha, promoção, Black Friday, oferta relâmpago, cupom de primeira compra, cupom de influenciador, lista VIP, indique um amigo, página de cupom.
---

# Coupon campaigns on Oltia

A campaign is **a page with real dates + a short link + the coupon shown to the right visitor + the e-mail the form promised**, all of which Oltia already has. Oltia has no checkout and keeps no coupon:

- **The customer creates the coupon in their checkout platform** (Hotmart, Kiwify, Eduzz, Ticto, Greenn, Mercado Pago, Stripe): the code, the discount, the validity, the usage limit. **Never invent a code.** Ask for it, or tell them where to create it and wait.
- **The site shows it, lets the visitor copy it, applies it in the buy link and switches on and off on the real dates.**

**Names in English:** URLs, page paths, slugs and form/field names are in English by default; use Portuguese ones only when the user explicitly asks. The page copy follows the audience: if the language of the site's content is not clear, ask the user once.

## 1. Ask first

1. **What is the coupon for?** A promotion on a date, a first purchase, influencers or partners, your ads, people leaving the page, your list, or customers referring friends.
2. **When does it really start and end?** Only real dates go on a page.
3. **Does the coupon already exist in the checkout?** With which code, and does the checkout accept the coupon in the link (which parameter)? Check the platform's own docs; do not guess the parameter.
4. **What is this campaign called?** A short name (`black-friday`, `influ`): its **slug**.

## 2. Pick the campaign

`oltia campaign list --goal <goal>` (MCP `get_campaign_catalog`) ranks the ready campaigns with reasons and cautions. Show one or two and let the customer choose.

| Campaign (`id`) | For | Creates |
|---|---|---|
| **Data comemorativa** (`seasonal`) | a promotion with a start and an end | the page, open only in the period; a before/after page at the same address; a short link; an offer bar |
| **Relâmpago** (`flash`) | 24 to 72 hours, one real deadline for everybody | the same, with the end shown |
| **Primeira compra** (`welcome`) | a welcome coupon for the contact | capture page, thank-you page with the code, the e-mail with the code |
| **Por influenciador ou parceiro** (`partner`) | one code per person, up to 20 | one page; a short link per partner; each partner's name and code on the page |
| **Por anúncio** (`ad`) | a code per ad campaign, on a page that exists | the code shown only to who came from that ad |
| **Recuperação na saída** (`exit`) | price objection on a sales page | one popup with the coupon, once per visitor |
| **Lista VIP** (`vip`) | who signed up gets it first | list sign-up, early page, public page, two e-mails |
| **Indique um amigo** (`referral`) | a coupon to pass on | share page (WhatsApp, copy link), short link |

**Several campaigns at once.** Every campaign has its own slug, and everything it creates carries it (page, short links, form, e-mail and rule keys). Run the commands again with another `--slug` for another campaign; they do not touch each other. One exception: a page shows **one** bar or popup at a time (`oltia-conversion`).

## 3. Build it

1. **Files:** in the site's folder (landing starter), `oltia campaign add <id> --slug <slug>` copies the campaign's files. The page goes to `/promo/<slug>`, or to the address the customer wants with `--path /black-friday`. `ad` and `exit` have no page: paste the lines from the top of `src/campaigns/<slug>.ts` into the page that shows the coupon. The offer bar of a dated campaign is three lines to paste into the layout, from the same place.
2. **Words, dates and code:** `src/campaigns/<slug>.ts`. Put the code exactly as created in the checkout, the real dates, the checkout link and (only if the platform documents it) the coupon parameter of the link. Replace every [bracketed] text.
3. **Plan:** `oltia campaign plan <id> --slug <slug>` with what applies:
   - `--date startAt=2027-11-26T00:00:00-03:00 --date endAt=2027-11-29T23:59:00-03:00` (`earlyAt` for the VIP list);
   - `--code BLACK20`;
   - `--partner ana:ANA10:"Ana Souza"` once per partner (handle, their code, their name);
   - `--ad google/price:GOOGLE10` once per ad campaign (`utm_source/utm_campaign:code`), `--target-path /offer` for the page that shows it;
   - `--site-url https://<site>` so links are real.
   It answers the page rules, short links, per-source coupons and e-mails, plus `links` (what to hand each partner or put in each ad) and `cleanup`.
4. **Deploy first, then `--apply`:** `oltia deploy`, then the same `plan` command with `--apply` saves the page rules, the short links and the per-source coupons, and registers the campaign for the switch (applied at the edge in seconds, no deploy). Adding a partner later is `plan … --partner <new> --apply`: no deploy.
   **On and off at any time:** `oltia campaign off <slug>` takes the bar, the coupon box, the popup and the campaign's page off the site in seconds, no deploy; `oltia campaign on <slug>` brings them back (`--until <instant>` for a new end). `oltia campaign status` says which are on. It works on the elements marked `campaign="<slug>"` (the starter's `OfferBar`, `CouponCode`, `ExitPopup`): a bar you write by hand needs `data-oltia-campaign="<slug>"`. A header coupon with no dates is a campaign too: register it with `update_site_campaigns` (MCP) and switch it the same way. Switching off never ends the coupon in the checkout: tell the customer.
5. **E-mails** (`welcome`, `vip`) are never applied by `--apply` (until the welcome e-mail is on, remove "enviamos também para o seu e-mail" from its thank-you page): `--out emails.json`, rewrite each with the customer, set `"enabled": true`, `oltia email save --file emails.json`, `oltia email test` (`oltia-email`).
6. **Check on a preview:** a dated page before, during and after with `?oltia_now=<instant>`; a partner's link (`/<handle>`) shows their name and code; `?utm_campaign=<ad>` shows that ad's code; the buy link carries the coupon when a parameter was set.

## 4. Honest campaigns only

Brazilian law (CDC art. 37 and 67, misleading ads; art. 49, 7 days to withdraw from an online purchase) and Oltia's abuse policy:

- **One real deadline, the same for everybody.** The date on the page is the coupon's end in the checkout. Never a timer that starts per visitor or restarts on reload. A flash sale lasts at most 72 hours; longer is a seasonal campaign.
- **"De/por" only with a price that was really charged.** The discount shown is the one the checkout applies.
- **A limit only if the checkout enforces it** ("100 primeiros cupons").
- **A partner's post with the link is an ad** and must say so (publi); tell the customer.
- **Referral rewards only if the checkout tracks who referred.** Oltia does not know who passed the coupon on.
- **Popups close with one tap** and never come back to who closed them.

Refuse the dishonest version, say why, and offer the honest one.

## 5. When it ends

The dated page closes by itself. Then remove what is left: `cleanup` in the plan lists the page rules, short links, per-source rules and e-mails to remove, and the campaign's files leave the site at the next deploy, together with any line you pasted into a page or the layout (a leftover import breaks the build). Tell the customer to deactivate the coupon in the checkout.

## 6. Hand-off

Tell the customer, in plain words: the campaign's address and short link, each partner's link, when it opens and closes, where the coupon must exist (their checkout, with the same dates), what to check in their analytics (`coupon_copy`, `begin_checkout`, leads by `utm_source`) and that sales per coupon are counted in the checkout's own report.
