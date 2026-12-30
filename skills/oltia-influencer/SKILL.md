---
name: oltia-influencer
description: Set up an influencer campaign on an Oltia site, end to end — one short link per influencer with standard UTMs (/maria, /joao, the link for the bio, the story or a QR code), a page that speaks to that influencer's audience (headline, coupon code, WhatsApp message), measurement for Meta, TikTok and GA4, and a way to tell which influencer brought which lead. Use when the user mentions influenciador, influencer, creator, parceiro, afiliado, "link da bio", "cupom do influenciador", "campanha com influenciadores", "quem trouxe mais lead", TikTok or Instagram partnerships or Spark/Partnership ads.
---

# Influencer campaigns on Oltia

Oltia already has every piece; this skill puts them together in one order so each influencer gets a link, a page and a number. The short link is `oltia redirects`, the matching headline is `oltia personalize`, the leads are `oltia-forms`, the pixels are `oltia-analytics`.

What Oltia does **not** do: find or contact influencers, contracts, paying a commission (it calculates one: section 6), a panel for the influencer to log in to, its own analytics. Say so if the customer asks. Who brought the most is read in the leads list (below) and in the customer's own GA4, Meta or TikTok.

**Names in English:** URLs, page paths, slugs and form/field names are in English by default; use Portuguese ones only when the user explicitly asks. The page copy follows the audience: if the language of the site's content is not clear, ask the user once.

## 1. Agree before building (ask, do not assume)

- **The campaign**: one name in lowercase, no spaces (`launch`, `blackfriday`). It is the base of every UTM.
- **Each influencer**: a handle in lowercase letters and digits (`maria`, `joaosilva`), the network they post on (`instagram`, `tiktok`, `youtube`) and, if the offer has one, their coupon code.
- **The offer and the page**: one page for everybody (`/offer`, from the `landing` starter: `oltia template landing`). Do not build one page per influencer: personalize the few things that change (section 4).
- **The action**: WhatsApp, lead form or checkout. One per page.
- **Ads on top?** If the customer will boost the posts (Spark Ads on TikTok, partnership ads on Instagram), the ad platform adds its own click id (`ttclid`, `fbclid`); Oltia keeps it with the lead (section 5).

## 2. Naming: one rule for every link

| UTM | Value | Example |
|---|---|---|
| `utm_source` | the network | `instagram`, `tiktok` |
| `utm_medium` | always `influencer` | `influencer` |
| `utm_campaign` | `<campaign>-<handle>` | `launch-maria` |
| `utm_content` | the placement, if there are several | `bio`, `story`, `reels` |

The campaign carries the handle on purpose: it is the only UTM a personalization rule can match on (besides source and medium), and it is what the customer filters by in GA4. Never change the names after the link is out.

## 3. One short link per influencer

The link is a redirect rule: the edge answers in seconds, no deploy, and the query string (`fbclid`, `ttclid`, `gclid`) is passed on.

```bash
oltia redirects add /maria /offer --status 302 \
  --utm-source instagram --utm-medium influencer --utm-campaign launch-maria
oltia redirects add /maria-tiktok /offer --status 302 \
  --utm-source tiktok --utm-medium influencer --utm-campaign launch-maria
```

MCP: `update_redirects {save: [{from, to, status: 302, utm: {source, medium, campaign}}]}`. Use 302: the destination may change. One rule per influencer **and** network, so the source is right.

Give the customer the final addresses (`https://<their domain>/maria`) to send to each influencer, and offer a QR code for printed material. To change the offer page later, change the rule's destination, not the influencer's link.

## 4. A page that speaks to each audience

The page is the same; a few elements change per influencer with `oltia personalize` (the edge edits the page before sending it: no flicker, no deploy). Mark the elements in the page once (`oltia-ab-testing` has the slot syntax): `hero_title`, `hero_subtitle`, `offer_cta` and `whatsapp_link` are already in the `landing` starter.

Save a JSON file with one rule per influencer, then `oltia personalize save --file <file>`:

```json
[{
  "key": "maria",
  "path": "/offer",
  "audience": { "utmCampaign": ["launch-maria"] },
  "changes": [
    { "target": "hero_title", "op": "text", "value": "Do jeito que a Maria usa" },
    { "target": "offer_cta", "op": "text", "value": "Quero com o cupom MARIA10" },
    { "target": "whatsapp_link", "op": "attr", "name": "href",
      "value": "https://wa.me/5511999999999?text=Oi%2C%20vim%20pela%20Maria%20(cupom%20MARIA10)" }
  ]
}]
```

- **WhatsApp with the origin.** The message that opens in the chat already says who sent the person, so whoever answers knows where the lead came from even if the form is skipped. Encode the text (`encodeURIComponent`).
- **Coupon.** The code is created in the customer's payment tool (Hotmart, Stripe, Mercado Pago…): Oltia does not create or validate coupons. The page only shows it, or applies it to the payment link when the tool takes it in the URL.
- **Only what is true.** Not "a Maria recomenda" unless she does; not a countdown or "últimas vagas" that is not real (`oltia-conversion`, section 2). Influencer content must be marked as an ad where the platform and the CONAR rules require it: remind the customer, it is the influencer's post that must say it.
- **A page under a live A/B test cannot be personalized** (the save is refused both ways). Pick one.
- Check each rule before announcing it: open `/offer?utm_campaign=launch-maria&oltia_personalize=maria` on the preview.

## 5. Measure: the pixel, the server and the lead

1. **Pixels.** Meta and TikTok are set with `oltia analytics set --meta-pixel <id> --tiktok <pixelCode>` (see `oltia-analytics`). Both start only after the visitor accepts the banner. For paid boosts, also turn on the server side (`oltia conversions`, tokens as secrets): leads that the browser lost still count and the ads optimize for them.
2. **The lead.** Every lead keeps the UTMs and the click ids of the session (`oltia forms list`), so `utm.campaign = launch-maria` says who brought it. `oltia forms export` gives the Excel for the customer to count per influencer.
3. **Events.** Make the main button a `generate_lead`, `contact` (WhatsApp) or `begin_checkout` event; they reach GA4, Meta and TikTok under the right names. Filter by `utm_campaign` there for clicks, leads and sales per influencer.
4. **The sale.** With the checkout connected (`oltia purchases`: Stripe, Hotmart or any other through the generic webhook), each sale shows the campaign that brought it. Without it Oltia cannot see the sale: the customer counts uses per coupon code in their payment tool.

## 6. Commission (only when the customer pays one)

`oltia partners` ties each sale to the influencer and does the sum, renewals and refunds included. It needs the checkout connected first (`oltia purchases`). **Ask for the numbers; never suggest a rate as if it were decided.** Agree on: the percent (flat, or tiers by active customers) or fixed amount, per product; for how many months; the days to wait before paying (default 7).

```json
{
  "program": { "holdDays": 7, "rules": [
    { "products": ["starter"], "fixed": { "amount": 30, "currency": "BRL", "onPayment": 2 }, "countsForTier": false },
    { "tiers": [{ "from": 1, "percent": 20 }, { "from": 5, "percent": 30 }], "months": 12 }
  ] },
  "save": [{ "key": "maria", "name": "Maria", "network": "instagram", "to": "/offer" }]
}
```

- `oltia partners save --file partners.json` also creates the short link `/maria` (campaign `partner-maria`), so skip section 3 for that person. Links from section 3 count too when the campaign ends in the partner's key (`launch-maria`).
- `products` are the names `oltia purchases list` shows. On Stripe, put `product` in the metadata of the Payment Link and of the subscription, and add `invoice.paid` and `customer.subscription.deleted` to the webhook endpoint, or renewals earn nothing.
- Each month: `oltia partners` (what is due), `oltia partners list --partner maria` (the statement), the customer pays outside, then `oltia partners paid maria`.
- Say what it misses: a sale from another device or with cookies refused, an influencer buying from themselves, and a refund of a Stripe subscription payment (`oltia partners void <id> --reason …`).
- Do one real or test purchase through the link before announcing it.

## 7. Weight: the page opens inside Instagram and TikTok

Influencer traffic opens in the app's in-app browser, on a phone, often on mobile data and with no cache. Before publishing:

```bash
npm run build && npm run preview     # in another terminal
oltia perf --url http://localhost:4322/offer --budget ads --device mobile
```

`--budget ads` adds three checks on the phone: the page's own files (budget 600 KB), its own JavaScript (100 KB) and the number of requests (40). Fix what it reports, largest first (usually one oversized image), until it has no findings. Run it on the preview of the deploy too (`--preview <deploymentId>`) before sending the links out. The ad pixels are not counted: they only load after consent.

## 8. Hand over

Tell the customer, in a short list: each influencer's final link (and QR), the coupon each one has, where to see the leads (`oltia forms list`) and in which tool to compare influencers (GA4/Meta/TikTok, filter by `utm_campaign`), and what was **not** done (payout, coupon creation, the post itself).
