---
name: oltia-seo
description: Make an Oltia site and its posts rank in search (SEO), get cited by AI assistants (GEO) and answer questions directly (AEO). Use whenever you create or change pages, write copy or posts, add a FAQ or structured data, plan many similar pages (services × cities, glossary, comparisons, products — programmatic SEO with CMS collections), set up the business profile, or the user asks about Google, Search Console, clicks or positions, whether a page is indexed, ChatGPT/Claude/Perplexity visibility, whether AI reads the site, broken links or 404s after a migration, indexing or "aparecer no Google", or proving ownership of the site (verificar propriedade, Bing Webmaster Tools, msvalidate, BingSiteAuth.xml, Meta domain verification, Pinterest claim, Yandex).
---

# SEO, GEO and AEO on Oltia

The platform already does the plumbing: pages and posts reach crawlers as plain HTML (no JavaScript needed), clean `/blog/<slug>` (and `/<collection>/<slug>`) URLs, canonical (the custom domain once verified), Open Graph, JSON-LD of each collection's type (`BlogPosting` for the blog), `sitemap.xml`, `rss.xml`, `robots.txt`, `llms.txt`, `llms-full.txt`, every page as Markdown at `/<page>.md`, and previews are `noindex`. **Your job is the part only the content can do.** Do it while you build, not afterwards.

What actually moves the needle, in order: (1) useful, specific, original content that answers the question in its first lines; (2) crawlable, fast, semantic HTML; (3) one consistent identity for the business across the web; (4) structured data as hygiene. Structured data and `llms.txt` do not rank anything by themselves and Google does not require them for its AI features: never promise results, never stuff them.

**Names in English:** URLs, page paths, slugs and form/field names are in English by default; use Portuguese ones only when the user explicitly asks. The page copy follows the audience: if the language of the site's content is not clear, ask the user once.

## Before writing anything: the business profile

Fill `site.business` in `src/site.ts` with **real** facts: `type` (`LocalBusiness`, `Restaurant`, `Dentist`, `Organization`, `Person`…), `phone`, `address`, `sameAs` (Instagram, LinkedIn, Google Business Profile…), `openingHours`, `logo`, `image`. Ask the customer for what you do not have; never invent. The home page turns it into `Organization`/`LocalBusiness` + `WebSite` JSON-LD. For a site that is **not** built from the Astro template (no `site.business`), save the same facts on the project instead (`oltia seo set --business-file business.json`, MCP `update_seo`): the edge writes the JSON-LD on the home page. Never both: a build that carries its own identity wins. Use the exact same name, phone and address in the footer and contact page (consistency is how assistants tie facts to the entity). After the custom domain is verified: `oltia env --write`, rebuild, deploy, so absolute URLs follow it.

## Every page (checklist)

- **One intent per page**, named by the customer's own words (what they would type or ask), not by internal jargon.
- `<Base title="…" description="…">`: title unique, ~50-60 chars, main term first (the layout appends the site name); description unique, 120-160 chars, says what the visitor gets. Never the same on two pages.
- **Exactly one `<h1>`**, matching the title's promise; `h2`/`h3` in order, never skipped, never chosen for size. Headings phrased as the questions or topics visitors have.
- **Answer first (AEO/GEO):** the first paragraph under the h1 and under each h2 answers the question in 1-3 plain sentences; details, examples, numbers and proof come after. Assistants quote self-contained passages, so each section must make sense alone.
- **Be specific and verifiable:** prices, ranges, places, years, steps, names, sources with links. Vague marketing copy is neither cited nor ranked. Say who wrote it or who stands behind it on About/contact pages.
- **Images:** `alt` that describes the picture (empty `alt=""` only for decoration), width/height set, `loading="lazy"` below the fold, modern formats (use `src/assets/` so Astro optimizes). Descriptive file names. Images uploaded to Oltia (`/_oltia/media/…`) get this from the edge: smaller copies with `srcset`/`sizes`, `width`/`height` and lazy loading (the first one on the page loads first, `fetchpriority="high"`). Write a plain `<img src="/_oltia/media/…" alt="…">`; a tag with its own `srcset` is left alone. Core Web Vitals (LCP, CLS) weigh on ranking and on ad cost.
- **Links:** real `<a href>` with descriptive text (never "clique aqui"); internal links between related pages; every page reachable from the navigation.
- **Content in the HTML, not behind JavaScript:** tabs, accordions and carousels must keep their text in the markup. Never render the main text client-side; crawlers (and most AI bots) do not run scripts.
- Language: keep `lang` right in `site.ts`; write for people in that language.
- 404 page exists and links home. Do not create thin, duplicate or near-duplicate pages (one page per city/service only when each has real, different content).

## Components (in `src/components/seo/`)

- `<Faq items={[{ q, a }]} />`: visible accordion + `FAQPage` JSON-LD. Use real questions customers ask (sales, support, the "People also ask" kind), answer in the first sentence, plain text, 3-8 per page, not the same FAQ on every page. Google no longer shows FAQ rich results for most sites; the value is the visible question-and-answer text, which mirrors how people prompt assistants.
- `<Breadcrumbs items={[{ name, href }]} />`: above the h1 on inner pages; not on the home page.
- `<Base schema={…}>` for extra types (`Service`, `Product`, `Article`, `Event`, `Person`…), built with `JsonLd.astro`. **Rule: markup must describe what is visible on that page, nothing more, nothing different** (no hidden prices, no fake ratings or reviews: that earns a manual action). Validate at search.google.com/test/rich-results.

## Page families: CMS collections (programmatic SEO)

When the site needs **many pages of the same shape** (a service per city, a glossary, comparisons, an FAQ hub, products, events, units of a chain), do not hand-write N Astro pages: make one **collection** per family and one entry per page. Entries go live without a build, enter `sitemap.xml` and `llms.txt`, and get the JSON-LD of the collection's type from their structured `data`.

1. **Decide if it is worth it.** Only when each page has real, different content: the city page names the neighbourhoods served, the local price range, the travel fee, a local testimonial, the real phone; a glossary entry defines the term and links to where it matters. Same text with the city swapped is a doorway page: Google treats it as spam and it drags the whole site. Ten good pages beat 500 thin ones. If you cannot write distinct facts for a page, do not create it; ask the customer for them.
2. **Create the collection** with a type: `oltia collections create services --name "Serviços" --type Service` (MCP `create_collection {projectId, slug, type}`). Types: `Article` (default; glossary, comparisons, guides), `FAQPage`, `Product`, `Service`, `HowTo`, `LocalBusiness` (one unit of a chain), `Place`, `Event`. The key is the URL segment: entries live at `/servicos/<slug>`. `update_collection` / `oltia collections update` changes name or type later.
3. **Give it a shell** in the build: copy `src/pages/blog/post/index.astro` to `src/pages/services/post/index.astro` (keep `<OltiaHead />`, `%oltia:title%`, `%oltia:description%` and `<OltiaPost />`), adapt the layout (CTA, contact, breadcrumbs), add `<OltiaData />` where the facts should show, build and deploy once. Without the shell the collection has no pages (the SDK can still read it). List it anywhere with `<OltiaPosts collection="servicos" limit={6} />`.
4. **Write the entries** with `data` of the type (validated; the error names the wrong field):
   ```bash
   oltia posts create --collection services --title "Eletricista em Campinas" --excerpt "…" --body-file campinas.md \
     --data '{"serviceType":"Eletricista","areaServed":["Campinas","Valinhos"],"price":"150","currency":"BRL"}' --publish
   oltia posts create --collection perguntas --title "Entrega" --data @faq.json   # {"questions":[{"q":"Entregam aos domingos?","a":"Sim, das 8h às 12h."}]}
   ```
   Fields: FAQPage `questions[{q,a}]` (a in Markdown); Product `price`, `currency`, `availability` (`InStock`…), `sku`, `brand`, `image`; Service `serviceType`, `areaServed[]`, `provider`, `price`; HowTo `steps[{name?,text}]`, `totalTime` (`PT30M`); LocalBusiness/Place `address{street,city,region,postalCode,country}`, `geo{lat,lng}`, `telephone`, `openingHours[]`, `priceRange`; Event `startDate` (with offset), `endDate`, `location{name,address,url}`, `online`, `eventStatus`; Article/BlogPosting `image`, `author`, `takeaways[]` (shown on top), `faq[{q,a}]` (shown at the end, declared as `FAQPage`). Images: an `/_oltia/media/…` url from `oltia images upload`.
5. **FAQ and HowTo are always visible:** the edge writes the questions and steps into the page (at `<OltiaData />`, else at the end of the entry), because Google requires FAQ content to be visible. Never put facts in `data` that the page does not show or that are not true: **no invented prices, ratings or reviews** (manual action, and the CDC).
6. **Link the family:** a hub page listing them (`<OltiaPosts collection=… />`; `perPage={12}` once there are many: it pages through `?page=2`…), links from related pages, and each entry linking to the hub and to 2-3 siblings. Unique title and excerpt per entry (the excerpt is the meta description).

## Blog posts (`oltia-blog`)

A post is a landing page for one question. Title = the question or the promise; excerpt = the 120-160 char description; first paragraph = the direct answer; `##` sections = sub-questions; a short "Resumo" or list for scannable facts; links to the site's pages and to sources; one image with a real `alt`. Update old posts instead of writing near-copies and republish (the edge shows the new text at once). Publish on a steady schedule (`schedule_entry`), not in bursts.

## Share preview (WhatsApp, social, Slack)

Every page gets a link preview without code: the edge writes `og:image` and `twitter:card summary_large_image` (absolute URLs on the canonical domain). Precedence: a page's own `og:image` (the build's) wins; then a post's cover (`oltia-blog`); then the site's default image; else a card Oltia generates (site name + post title, or site name + business description). Set the default with `oltia seo set --default-image foto.jpg` (uploads it; or MCP `update_seo {defaultImage: "/_oltia/media/<name>"}`, an image of the site, ideally 1200×630) and the card accent with `--brand-color "#d9480f"` (MCP `brandColor`); `none` / `null` clears. Applied in seconds, no deploy. Ask the customer for a real photo or their logo on a branded background: it beats the generated card.

Entries of **every collection** (guides, services, products), not only the blog, get their own generated card, or their `coverImage`; check one entry of each collection you created, not just a blog post.

Icons come from the logo: `oltia seo set --logo logo.png` (uploads it; it must be an image of the site, an external URL gets no icons) and Oltia makes `favicon.ico`, `apple-touch-icon`, the 192/512 icons and `site.webmanifest`, with `theme-color` from `--brand-color`. The edge serves them only where the build has no file of that name and writes the tags only where the page has none; keep `<OltiaHead />` in the layout. Check: `curl -sI https://<site>/favicon.ico` answers 200.

Check it: `curl -s https://<site>/<page> | grep -E 'og:(title|description|image)'` → title, description and an image URL that opens. WhatsApp caches the preview of a URL for days: check before the customer shares; to refresh a link already shared, share it with `?v=2`. Facebook's Sharing Debugger (developers.facebook.com/tools/debug) shows and refreshes their copy.

## Title, description and share picture per page (no deploy)

To change what Google and a link preview show for one page without rebuilding (match an ad's headline, fix a weak title, a campaign picture): `oltia pages set /pricing --title "Preços do plano Pro" --description "…" --og-image foto.jpg` (a local file is uploaded; or a `/_oltia/media/<name>` path; `none` clears) — MCP `update_pages { save: [{ path: "/precos", title, description, ogImage: "/_oltia/media/<name>" }] }`. The edge replaces the page's `<title>`, meta description, `og:title`/`og:description`/`og:image` and the `twitter:` equivalents, in seconds. Exact pages only (no `/lp/*`); works on a language path too (`/en/pricing`). Prefer fixing the source for good when you next deploy; same writing rules as § Every page. `twitter:site` is written on every page from an `x.com`/`twitter.com` profile in `seo.business.sameAs`.

## Multilingual sites

Translate only for a real audience, with real translations reviewed by someone who reads the language; never publish machine-spun copies to catch more searches (thin duplicates hurt the whole site). A page not translated yet is fine.

1. Declare the languages: `oltia seo set --locales pt-BR,en,es` (first = default; MCP `update_seo { locales: { default: "pt-BR", others: ["en", "es"] } }`; BCP 47, at most 10). The default lives at the root; each other language under `/<tag in lowercase>/`: `/en/`, `/es/`, `/pt-pt/`.
2. Build pages: the same path under the prefix (`/about` ↔ `/en/about`), with `<html lang>` set (`<Base lang="en">`; the template's `src/pages/en/`). Keep slugs paired when you can: the edge pairs `/x` with `/<lang>/x`.
3. Entries: `create_entry` with `locale: "en"` and `translationOf: "<slug of the original>"` (or the same `translationKey` on every version); CLI `oltia posts create --locale en --translation-of <slug>`. Slugs are unique per collection and language, so a translation may translate its slug. They live at `/en/<collection>/<slug>`.
4. Automatic, no code: `hreflang` alternates with `x-default` (pages and linked entries), `og:locale` + `og:locale:alternate`, `html lang` on entries, `sitemap.xml` alternates, one feed and llms.txt per language (`/en/rss.xml`, `/en/llms.txt`; the root ones are the default language's and list the others), entry lists showing the page's language only.
5. Never redirect by the browser's language (Google advises against it: crawlers would see one version); link the versions with a visible language switcher instead. **Offer the customer the language suggestion** (their choice, off by default): `oltia seo set --suggest-language on` (MCP `update_seo { locales: { default, others, suggest: true } }`) makes the edge add one line at the top of a page that exists in another language, shown only to a visitor whose browser prefers that language ("This page is available in English", a link, a close button). The HTML is the same for everyone, so search engines are unaffected; closing it is remembered in the visitor's browser. `off` removes it.
6. `oltia seo` checks `lang` per language folder, valid and reciprocal hreflang, and lists pages with no translation (info only).

## Markdown for AI agents

The edge serves every page as Markdown too, converted from the build's HTML (main content, no menus or footers): `/<page>.md` (`/index.md` for the home), any page with `Accept: text/markdown`, and `/llms-full.txt` (the summary, then every page and entry, up to 1 MB). `llms.txt` links to those `.md` versions. Nothing to build; a `.md` file or `llms.txt` of your own in `public/` wins. `noindex` pages are never listed. What helps the conversion is what helps SEO: real headings, the main text inside `<main>`, tables as `<table>`, images with `alt`.

## AI crawlers

`robots.txt` allows everyone by default. **The customer decides; ask before blocking anything.** Read it with `oltia seo show` (MCP `get_seo`) and change it with `oltia seo set --ai-training block|allow --ai-search block|allow` (MCP `update_seo`): applied in seconds, no deploy. Know the difference when the customer asks: **search/answer bots** (OAI-SearchBot, Claude-SearchBot, PerplexityBot) decide whether the site can be cited; **training bots** (GPTBot, ClaudeBot, Google-Extended) feed models; **user fetchers** (ChatGPT-User, Claude-User) read a page when a person asks for it. Blocking training does not remove the site from answers. Default recommendation: allow all, since being cited is the point. A `public/robots.txt` in the build still replaces the generated one (use it only for rules the setting cannot express, and keep the sitemap line).

## Moving a site, noindex and robots per page

- **Migration from WordPress, Wix or another host:** before switching the domain, list the old URLs (the old `sitemap.xml`, Search Console's pages report) and keep each slug where you can. Every URL that changes gets a **301** to its new page: `oltia redirects add /2023/05/old-post /blog/old-post`, a whole section with one rule (`oltia redirects add "/category/*" "/blog/:splat"`), or many at once with `oltia redirects import redirects.csv` (`from,to,status`, or a WordPress Redirection export as is: the header names the columns; a Netlify `_redirects` file works too; `--dry-run` first, then read `skipped`). MCP: `update_redirects { save: [...] }`. Applied in seconds, no deploy, before any build file. Do not send everything to the home page (Google treats it as a 404); let URLs with no equivalent 404. Never 301 a path to itself; loops and chains of more than 20 redirects are refused.
- **Keep a page out of Google:** `oltia pages set /thank-you --noindex on` (MCP `update_pages`): `X-Robots-Tag: noindex` and out of `sitemap.xml`, no deploy. Use it for thank-you pages, ad-only landing pages and duplicates. Prefer `noindex` to blocking: a page blocked in `robots.txt` can still be indexed from links and its noindex is never read.
- **Ask crawlers not to fetch a path** (internal areas, endless filters): `oltia pages set "/interno/*" --disallow on` adds a `Disallow:` line to the generated `robots.txt`. A `robots.txt` in the build replaces the generated one, rules included.
- Check with `oltia redirects` / `oltia pages` and `curl -sI https://<site>/old-url` (status and `location`).

## Indexing and Google Search Console

Search engines find the site through `sitemap.xml` and links; Oltia also pings **IndexNow** (Bing, Yandex and others) when pages or posts change. Google ignores IndexNow: **connect Search Console** instead. Indexing takes days to weeks: never promise dates.

**Get on Google, the short way (offer it after the first live deploy, and whenever the customer says "quero aparecer no Google"):**
1. `oltia search-console connect`. If it answers `connectUrl`, give the customer that link in one line ("abra, entre com a conta Google do negócio e aprove; leva 1 minuto"), then run `connect` again.
2. `oltia search-console status` until `active` (about 5 minutes). Oltia verified the site, added the property and submitted `sitemap.xml`: nothing to paste, no code, no deploy.
3. `oltia search-console inspect /` and one or two key pages: say in plain words whether each is on Google and, if not, why. Fix what the status names (noindex left on, canonical elsewhere, no internal links, thin content).
4. Tell the customer the honest timeline: Google decides when to index, usually days to weeks; a new site with no links can take longer. Google has **no API to request indexing** (its Indexing API is only for job postings and livestreams: never use it for other pages). The one way to nudge a single page is the **Request indexing** button inside Search Console, so make it one click: each `inspect` answer carries `inspectionResultLink`, Google's own link to that page's inspection screen. For the home page and the best two or three pages that are not indexed, give the customer that link and say: "abra, clique em **Testar URL ao vivo** e depois em **Solicitar indexação**" (needs the Google account that approved the connection; Google limits how many requests a day, so only the pages that matter). Never build that link yourself (its `id` is opaque): use the one the answer returns. Nothing more to do for pages already indexed.
5. A few days later, `oltia search-console performance` and report plain numbers.

**Connect (once per site, after the site is live):** `oltia search-console connect` (MCP `connect_search_console`).
- The first time for the account it answers `connectUrl`: the person opens it signed in to Oltia and approves Google with the Google account that should own the property (once per account; the CLI opens the browser when it can, otherwise send them the link). Then run `connect` again.
- Oltia then verifies the site by itself (the edge writes Google's verification tag on the home page: no deploy, nothing in the code), adds the property for the site's main address (the custom domain once it is primary, else the Oltia address) and submits `sitemap.xml`. Status `verifying` usually turns `active` within 5 minutes: check with `oltia search-console status` (MCP `get_search_console`). `failed` = Google never saw the tag: make sure the site is published on that address and connect again. `reconnect` = the Google grant is gone: send the new link.
- When the primary domain changes, Oltia moves the property and resubmits the sitemap by itself. Never add a verification meta tag or file to the build yourself: use `oltia seo verify` (below).

**Read how the site does on Google** (data lags 2-3 days; a new property starts empty): `oltia search-console performance` (MCP `get_search_performance`): totals and top rows with clicks, impressions, CTR (0-1) and average position, by `--by query` (default), `page`, `country`, `device` or `date`, over `--from/--to` (default the last 28 days), filters `--query`, `--page /blog/`, `--country BRA`, `--device mobile`. Use it to pick what to write or improve:
- many impressions, low CTR → rewrite that page's title and description to match the query;
- position 5-20 → strengthen the page (answer first, more specific content, internal links to it);
- queries with no matching page → a new page or post for that question.
Report plain numbers to the person ("120 cliques e 4.300 aparições nos últimos 28 dias; posição média 9"), never a projection.

**Is this page on Google?** `oltia search-console inspect /blog/my-post` (MCP `inspect_url`): `indexed`, `coverageState` (why not: "Discovered - currently not indexed", "Crawled - currently not indexed", "Duplicate, Google chose different canonical", blocked by robots or `noindex`…), last crawl, Google's canonical vs the page's own, sitemaps that list it. Fix what it says (noindex left on, a canonical pointing elsewhere, a thin page, no internal links) and tell the person Google recrawls on its own schedule; "Discovered/Crawled - not indexed" is a quality and links question, not a technical bug. About 2,000 inspections a day per site: inspect the pages that matter, not the whole site in a loop.


## Proving the site is theirs (Bing, Google, Meta, Pinterest, Yandex)

Providers ask for proof of ownership before they show a site's data or let it run ads. **Oltia puts the proof on the live site for you** (the edge writes the meta tag on the home page or serves the file, no deploy, never on a preview), so never edit the build for it. Verify the site's **main address** (the primary custom domain, else the Oltia address): the other addresses redirect to it.

1. **Google:** `oltia search-console connect` (above). Only when the customer insists on a Search Console account Oltia is not connected to: they add a **URL prefix** property, choose *HTML tag*, and you add the tag as in step 3.
2. **Bing Webmaster Tools** (bing.com/webmasters), easiest first:
   - **Import from Google Search Console** (once Google is verified): sign in at Bing, *Import*, pick the site. No code, sitemap included.
   - Or *Add site manually* → type the main address → **HTML Meta Tag**: the person copies the whole `<meta name="msvalidate.01" …>` line and gives it to you (the XML File method works too: send the downloaded `BingSiteAuth.xml`). Skip *CNAME record to DNS* unless they own the domain and prefer it.
   - Then submit `sitemap.xml` in Bing (*Sitemaps*). IndexNow already tells Bing about changes.
3. **Add what they pasted:** `oltia seo verify add '<meta name="msvalidate.01" content="…">'` (quote it), or `oltia seo verify add ~/Downloads/BingSiteAuth.xml`, or a bare code with `--provider bing|google|yandex|meta|pinterest`. MCP: `update_seo { verifications: { add: [{ value: "<the pasted text>" }] } }`. Oltia keeps only the code; anything else (another tag name, a script) is refused with where to copy it from.
4. **Check, then Verify:** `oltia seo verify check` opens the live site as the provider will (exit 1 while something is missing; wait a minute after adding). When it says everything is live, tell the person to click **Verify** at the provider.
5. **Keep it:** providers re-check from time to time, so do not remove a verification after it passes. `oltia seo verify` lists them; `oltia seo verify remove <provider>` only when the customer leaves that provider.

Others: **Meta Business** (Business settings → Brand safety → Domains → *Meta-tag verification*, needed for ads and link editing), **Pinterest** (Settings → Claimed accounts → Websites → *Add HTML tag*), **Yandex Webmaster** (*Meta tag*). Same steps 3-5. **DNS methods** (TXT/CNAME, a "domain property"): only for the customer's own domain, created by them at their DNS host; never for the Oltia address. Prefer the meta tag: it needs no DNS access.

## Is AI reading the site? (crawler visits)

`oltia crawlers` (MCP `get_crawler_activity`) shows the crawler requests the edge counted in the last 30 days (`--days` up to 90): `ai` answers the question in one line (hits, which AI bots, last visit), then per category and per bot the pages read and the errors returned. Categories: `search` (Googlebot, Bingbot…), `ai_training` (GPTBot, ClaudeBot, CCBot…), `ai_search` (OAI-SearchBot, Claude-SearchBot, PerplexityBot: what lets the site be cited), `ai_user` (ChatGPT-User, Claude-User, Perplexity-User: a person asked about the site right now), `social` (link previews), `seo` (SEO tools). Filter with `--category ai_search` or `--bot GPTBot`. Reading it:
- no AI search bots at all → check `oltia seo show` (not blocked?), that `llms.txt` and `sitemap.xml` answer, and that the content is worth citing; new sites take weeks to be discovered;
- a bot getting 404s or 5xx on real pages → fix the links or add redirects;
- `ai_user` visits = people are asking assistants about the business: tell the customer, it is good news;
- `verifiedHits` = the request came from the operator's published addresses; `verification: unlisted` = the operator publishes nothing to check (Bytespider, SEO tools), so those are counted as they say;
- `spoofed` = requests using a real crawler's name from elsewhere (scrapers pretending to be GPTBot or Googlebot): already left out of every total; mention them only if the customer asks about strange traffic, and never "block GPTBot" because of them;
- `countries` per bot, and `--country BR` to see one country's crawlers.
Counts only, no visitor data. A crawler using a browser's user agent from a home connection cannot be told from a person. Blocking a crawler is the customer's decision (§ AI crawlers).

## Is each page found? (Google, Bing, AI)

`oltia visibility [path]` (MCP `get_page_visibility`) answers "is this page in Google? in Bing? do the AIs read it?" per page: `google` and `bing` (state and reason, last crawl, the crawler's last *verified* visit and the status it got), `aiSearch` (OAI-SearchBot, Claude-SearchBot, PerplexityBot… last read), `aiCitations` (an AI fetched it because someone asked), `aiReferrals` (people the assistants sent). Act on `warnings` first: a crawler getting an error (fix or redirect), a page Google does not index (read the reason), a popular page no AI-search crawler read (link it from the home page and the sitemap), robots.txt or a page rule blocking it.
- Google's states need Search Console (`oltia search-console connect`); Bing's need Bing Webmaster (`oltia bing connect`: give the person the link; no API key). ChatGPT search and Copilot use Bing's index, so connect both. States fill in within a day, a few pages an hour.
- Signals, not proof: no AI says what is in its index. Say "signs that…", never "it is in ChatGPT".

## People vs robots, and visits from AI assistants

`oltia traffic` (MCP `get_site_traffic`) answers "how much of my traffic is people?" and "do people arrive from ChatGPT?": page views by class (`human`, `suspect`, crawlers, `agent_signed` for a signed agent such as ChatGPT's), the share of people vs robots, countries of people apart from robots, where people came from (`ai`: chatgpt, perplexity, gemini, copilot, claude…; `search`; `social`; `other`; `direct`) and, under `aiReferrals`, which pages the assistants sent people to (`--path /blog/x` for one page). Reading it:

`oltia audience` (MCP `get_site_audience`) answers "did the campaign bring people, and to which page?": sources with landing pages, paid visits per ad network, campaigns, pages, devices, states and hours. Unique visitors are per day (never add them up as a monthly number), arrivals count reloads, and an ad platform's clicks are usually more than the arrivals.
- visits from `ai` on a page = the assistants cite it: tell the customer which pages and keep them fresh;
- many `suspect` or robot page views = scrapers; nothing to do unless the plan's requests run short;
- say "about" and quote `note`: `suspect` is an estimate, and apps that send no Referer show as direct.
Aggregates only: Oltia never keeps an IP, a user agent, a cookie or who the person is.

## Broken links and 404s (after a migration)

`oltia not-found` (MCP `get_not_found`) lists the paths that answered 404, most hit first, with first/last seen and, when a live page probably replaced it, `suggestedRedirect` (`same_page`: the old `.html`/`.php` address; `same_slug`: a post that moved, e.g. WordPress `/2024/05/x/` → `/blog/x`; `similar`: a typo). After moving a site from WordPress, Wix or another host, run it a few days after going live:
1. For each path with real hits, check the suggestion is truly the same content (open both); ask the customer when unsure.
2. Add it as a **301** redirect rule (the site's redirect rules, `oltia redirects` / MCP `update_redirects`). No good target → leave the 404 (never redirect everything to the home page: Google treats that as a soft 404).
3. Fix internal links in the build that point to missing paths (`oltia seo` lists broken links) and deploy.
4. Ignore bot probes (`/wp-login.php`, `/xmlrpc.php`, `/.env`): they are noise, not broken links.

## Verify before telling the customer it is done

1. `npm run build`, then `oltia seo` (offline, audits `dist/`: lang, viewport, title and description unique and sized, one h1, heading order, alt, broken and generic links, JSON-LD validity and FAQ visibility, placeholder text left from the template, noindex (allowed only on the 404 and on the thank-you pages: `/thank-you`, `/thanks`, `/purchase/thank-you`, and the older `/obrigado`, `/obrigado-compra`), robots.txt, and on multilingual builds `lang` per language folder, hreflang and missing translations); it exits 1 on an error (`--strict`: on a warning too). Fix every error, weigh the warnings. `oltia deploy` and `oltia doctor` also summarize it (the deploy is never blocked).
2. `oltia preview --local` (in the background), open `http://localhost:4322/` and view the page source: the main text and `<script type="application/ld+json">` are in the first HTML.
3. After going live: `curl -s https://<site>/ | grep -i -E "<title|description|canonical|ld\+json|og:image"`, and `/sitemap.xml`, `/robots.txt` answer 200; the `og:image` URL opens a picture (the share preview).
4. Connect Search Console if it is not yet (`oltia search-console status`), and a few days after a migration check `oltia not-found`.
5. Tell the customer what you did **and what only they can do**: approving Google once (the Search Console link), a Google Business Profile for local businesses, reviews, profiles in `sameAs`, being mentioned by other sites. Those off-site signals weigh as much as the site.
