---
name: oltia-ab-testing
description: "Run an A/B test on an Oltia site: compare versions of a page, a blog post or a product page (headline, offer, price, button, image, layout) to see which gets more leads, clicks or sales. Use when the user asks to test, compare versions, \"teste A/B\", improve conversion, or asks which headline, offer or page works better."
---

# A/B tests on Oltia

The edge shows each visitor **one** version of a page **at the same URL**, and remembers it for that browser. No redirect, no flicker, no script in the browser. Oltia keeps no visitor data and computes no results: the customer reads them in their own analytics (PostHog, GA4, Umami). So a test needs analytics first.

**Names in English:** URLs, page paths, slugs and form/field names are in English by default; use Portuguese ones only when the user explicitly asks. The page copy follows the audience: if the language of the site's content is not clear, ask the user once.

## 1. Agree the test (ask the customer, do not assume)

- **One hypothesis, one change** a visitor will notice: headline, offer, price framing, main button, hero image, page length. Not a color tweak.
- **The goal**: what counts as a win. An event the site already sends (`generate_lead`, `whatsapp_click`, `begin_checkout`…, set as `goal`) or a goal of the test (`goals`): a click on a button, a visit to the thank-you page, with a `value` (the price) if it matters. When the win is a **sale on an external checkout**, a click on "buy" is not the sale: connect the checkout first (`oltia purchases`, MCP `get_purchases`; the checkout's key is entered on the page `get_key_link` answers) and judge the test by `experiments[]` there (sales and revenue per variant), not by `begin_checkout`.
- **Who** enters: everybody, or only some (campaign `utmSource/utmMedium/utmCampaign`, `device`, `country`). And **how much** traffic (`traffic`, % of those): start low on a risky change and raise it later.
- **Enough traffic?** Ask roughly how many visitors the page gets a week. With little traffic only big differences can be told apart: test a bold change, plan for weeks, never call a winner after a few days or a handful of conversions.

## 2. Analytics first

`get_experiments` returns `measurable`. If `false`, set up a provider first (skill `oltia-analytics`, `update_analytics`), or visitors are split and nobody can read the result. Every event then carries `ab_<experimentKey>=<variant>`.

- **PostHog (recommended for testing: it computes who is winning and by how much).** `connect_posthog` (CLI `oltia posthog connect`): if not connected, give the person `connectUrl`; they open it signed in to Oltia and approve Oltia in PostHog, once per PostHog login. Each site lands on its own PostHog project, found by its key (`phc_…`): if `connect_posthog` lists the site under `unmatched`, its project is in a login not connected yet (the person switches login in PostHog and opens `connectUrl` again; CLI `oltia posthog connect --another`) or the key is wrong. From then on every test that starts on a site sending to PostHog becomes a PostHog Experiment by itself (variants, exposure, goals), and pausing or ending the test does the same there. Read the result with `get_experiment_results` (CLI `oltia experiments results <key>`). If a test shows `posthog.error`, tell the person and save the test again to retry; `posthog_reconnect` means connecting again. Never edit the experiment in PostHog: Oltia steers it.
- **GA4:** register `ab_<key>` as an event-scoped custom dimension and compare the goal per variant in Explorations; GA4 has no experiment screen, so the customer judges the difference themselves.
- **Umami:** filter the goal event by the `ab_<key>` property.

## 3. Make the variant: pick the lightest way

- **Change elements (usual).** Mark what may change in the page with a slot: `<h1 data-oltia-ab="hero_title">…</h1>`, `<a data-oltia-ab="main_cta" …>`, `<img data-oltia-ab="hero_img" …>`, or use an `#id`. Then the variant lists `changes`: `text` (new text, never markup), `attr` (`href`, `src`, `alt`, `title`, `aria-label`, `placeholder`, `value`, `class`, `target`; links and images: a site path, https, mailto or tel), `hide` (take a block out). Add the slots to the page, deploy, then start the test. Works the same on blog posts and product pages.
- **A whole other page.** When the layout differs, build it as a normal page (`/lp-b`), deploy, and use `page`. Do not link to it from the site. The edge adds the canonical to the test URL and marks it noindex.
- **A section.** `path: "/blog/*"` or `"/produtos/*"` applies the same `changes` to every page under it (every post, every product). Only `changes`, never `page`.

## 4. Start

```json
{ "key": "hero", "name": "Hero headline", "path": "/", "traffic": 100,
  "audience": { "device": ["mobile"], "utmSource": ["google"] },
  "goal": "generate_lead",
  "goals": [ { "name": "thanks", "kind": "pageview", "path": "/thank-you", "value": 197 } ],
  "variants": [
    { "key": "control" },
    { "key": "b", "changes": [ { "target": "hero_title", "op": "text", "value": "Frete grátis hoje" } ] }
  ] }
```

`oltia experiments save --file hero.json` (MCP: `update_experiments { save: [...] }`). The first variant is the control (no `changes` = the page as it is). Live within seconds, no deploy. **Check before telling the customer:** open the test URL with `?oltia_variant=b` and `?oltia_variant=control` on the preview, and `?oltia_debug=1` to see `experiment_view` and `experiment_goal` in `window.oltia.events`. A slot that does not exist is skipped silently: if the variant looks unchanged, the slot name is wrong.

## 5. While it runs

Do not edit the variants (the result would mix two tests): to change one, end the test and start a new key. Raising `traffic` is fine (people already in a group keep it; a visitor keeps their group until the test ends). A campaign audience counts the campaign the visitor landed with, on any page of the session. Let it run whole weeks. A test stops by itself after 60 days (max 180) and everyone then sees the original page. Two running tests cannot cover the same page.

## 6. Decide and finish

With PostHog connected, `get_experiment_results` gives, per goal, exposures, conversions, rate, the chance each variant beats the control and whether PostHog calls it significant; `leader` appears only when a variant is significant with at least 95% chance to win. Report it in plain words ("B converte 7,9% contra 5,0%, 99% de chance de ser melhor, já com 2 mil visitantes"). Without PostHog, read it in the customer's analytics. When there is a clear, sustained difference on the goal (and enough conversions on both sides):

```bash
oltia experiments end hero --winner b      # everyone gets b now, no deploy
```

Then make the winner the real page at the next deploy and `oltia experiments remove hero`. No clear difference is a result too: `end hero` (no winner), keep the original and try a bigger change. `pause` gives everyone the original without ending the test.

## What to tell the customer

The test uses one small first-party cookie per test that only remembers which version the browser saw (no identifier, nothing about the person); mention it in the privacy policy. Results are in their own analytics, not in Oltia.
