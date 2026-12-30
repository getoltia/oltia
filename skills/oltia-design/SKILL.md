---
name: oltia-design
description: Give an Oltia site (Astro) a look of its own — palette, type, layout, hero, images, motion and copy chosen for this business, never the generic SaaS or template look. Use before building a new site or page, when restyling one, and whenever the user says design, visual, layout, "deixar bonito", "mais bonito", "mais profissional", "cara de template", "cara de IA", "genérico", "identidade visual", cores, fonte, tipografia, logo, hero, "primeira dobra", or shares a reference site they like.
---

# Design on Oltia: a site that looks like this business

Work like the design lead of a studio known for giving every client an identity nobody mistakes for anyone else's. The customer has already seen a hundred sites that look the same; the point of this site is to look like **their** business, not like a starter, a SaaS landing page or something an AI made.

**The rule that overrides your taste: never ship the generic look.** No SaaS kit, no template chrome, no "AI site" defaults (section 3). Every free choice goes to something specific to this business.

**The customer's words override everything in this skill.** It is their site: they can ask for any style, any colors, any layout, animations, a parallax hero, an animation library, even the look this skill calls generic. Then you build what they asked, well. This skill only decides what you choose when they leave a choice to you. When a request has a real cost, say it in one sentence and offer the lighter way, then do what they decide: a heavy animation on a page that receives ads ("isso deixa a página mais pesada no celular de quem vem do anúncio; posso fazer a mesma animação só com CSS"), motion without `prefers-reduced-motion`, text that fails contrast. Never refuse or water down a visual request for taste. The only lines that do not move are platform rules, not design: the site stays static, no secret in the code, no invented proof (section 7), the Oltia components, slots, events and consent banner keep working (section 9).

This skill sets the look. The site's structure, deploy and checks are `oltia-astro-site`; conversion elements are `oltia-conversion`; SEO is `oltia-seo`. Never break what they rely on (section 9).

**Names in English:** URLs, page paths, slugs and form/field names are in English by default; use Portuguese ones only when the user explicitly asks. The page copy follows the audience: if the language of the site's content is not clear, ask the user once.

## 1. Ground it in the business (ask, do not assume)

Distinctive choices come from the subject, not from a style trend. Before designing, know:

- **What the business is and who it is for.** A pediatric dentist in Curitiba, a specialty coffee roaster, a tax accountant for doctors, a surf school. A page for kids' parents looks nothing like a page for CFOs.
- **The choices that are the customer's:** languages (and the language suggestion), light/dark, cookies, contact. The list and where each is set: `oltia-astro-site` § Offer the customer these choices.
- **The one thing the page must get the visitor to do** (book on WhatsApp, buy, leave an e-mail, read). The design serves that action.
- **What they already have:** logo, brand colors, fonts, photos of the place, the product, the team, the work. Real material beats anything you invent. Ask for it.
- **Where visitors come from:** an Instagram or TikTok ad opens on a phone, in the app's browser, with a thumb; a Google search may be a desktop. Design for the first one first when ads are the plan.
- **One or two sites they like, and why** (optional). Take the reason, never the look: do not copy another site's layout, art or brand.

If the brief is thin, propose the subject, the audience and the page's job yourself in two lines and confirm before going on. Use the business's own world for ideas: its materials, its tools, its vocabulary, its city, the textures and colors a customer of it actually sees.

## 2. Plan in two passes, then build

**First pass: a short design plan.**

- **Color:** 4 to 6 named hex values (background, text, one or two brand colors, a quiet surface, a line color). Start from the customer's brand colors when they exist.
- **Type:** the typefaces and their roles (section 4).
- **Layout:** one sentence per section on what it does, and an ASCII wireframe of the first screen on a phone and on desktop. Say the alignment (left, centered, an asymmetric grid) and why.
- **The memorable thing:** the one element people will remember (a big type treatment, the product photographed in its setting, a hand-drawn map of the neighborhood, the price written like a menu). Spend boldness there and keep the rest quiet.

**Second pass: check the plan against the brief and against the defaults.** Ask yourself: "If I got a similar brief for a different business, would I land on the same plan?" Any part where the answer is yes is a default, not a choice: change it, and say what you changed and why. Then run the swap test from section 3.

**Show the plan to the customer** (palette, type, the first-screen wireframe, the memorable thing) in plain words before writing much code. A visual change goes live only with their OK (`oltia-astro-site` § Show the customer).

**Write it down.** Keep the plan in `DESIGN.md` at the root of the site: tokens, fonts, the memorable thing, what was tried and dropped. Read it before any later change so the site stays one design instead of drifting toward the defaults with each edit. Put the tokens in CSS custom properties in `src/layouts/Base.astro` (the starters already use `--bg`, `--fg`, `--accent`, `--muted`, `--line`); components use the variables, never loose hex values.

## 3. Never generic

The starter is a working skeleton, not a design. **Its look is a default too:** replace its palette, its type and its hero treatment for every customer. Keep its components, slots and events (section 9).

**The swap test.** Replace the business name and the photos with another business's. If the page still works unchanged, it is generic: redo the hero, the type treatment and the palette until it could only belong to this business.

Defaults that make a site read as template or AI-made. Do not reach for any of them unless the brief asks for it:

- **The SaaS landing kit:** centered hero with a gradient headline, a subtitle and two buttons; a row of three identical icon cards ("Rápido / Seguro / Fácil"); a logo strip; a testimonial carousel; a three-column pricing table; a closing "Pronto para começar?" band. A local business is not a software product: do not dress it as one.
- **The card kit:** every piece of content chopped into identical rounded cards, one border-radius on everything regardless of hierarchy, the same soft grey shadow (`rgba(0,0,0,.1)`) under each, gradient washes and blurred blobs as decoration, glassmorphism.
- **The big-number hero:** a huge number, a small label, supporting stats and a gradient accent. Use it only when the number truly is the story.
- **AI palettes:** warm cream (near `#F4F1EA`) with a high-contrast serif and a terracotta accent (near `#D97757`); near-black with one acid-green or vermilion accent; purple-to-blue gradients; tinted near-black (`#0B0B0B`, `#111`) standing in for black.
- **Template chrome:** a tracked-out ALL-CAPS eyebrow above every heading; one word of the headline in italic, bold or a different color; meta strings joined with middle dots (`A · B · C`); labels like `WORD — fragment`; a monospace face for small labels; `→` appended to every link and button; numbered markers (`01 / 02 / 03`) on content that is not a sequence.
- **Filler visuals:** emoji or generic line icons standing in for real content, stock photos of smiling people at laptops, abstract 3D shapes, AI-generated people. A real photo of the place, the product or the owner beats all of them; when there is none, use type, color and the business's own objects, not stock.
- **Motion everywhere:** fade-and-slide-up on every section, hover lift on every card, parallax, scroll-jacking.
- **Filler copy:** "Transforme seu negócio", "Soluções inovadoras", "Excelência e qualidade", "Sua jornada começa aqui". Section 8.

All of these are legitimate for some brief; the problem is reaching for them on every brief. Each one costs the page a little of its identity.

## 4. Type within the speed budget

Type carries the personality of the page. One family or two; if two, clearly different (a display face for headlines, the system font or one text face for body).

- **Choose deliberately**, from the subject: a bakery, a law firm and a skate shop do not share a typeface. Skip the faces you would use on any project (Inter, Poppins, Montserrat, Playfair as reflexes).
- **Self-host it.** Put the `woff2` in `public/fonts/`, subset to the characters the site uses (Latin plus Portuguese accents), one or two weights, `font-display: swap`, and `<link rel="preload" as="font" type="font/woff2" crossorigin>` for the headline face only. **Never load fonts from Google Fonts or another CDN**: it is a third-party request on every visit (LGPD: the visitor's IP goes to a third party before consent) and it slows the first screen. Use only fonts whose license allows web embedding (the SIL Open Font License covers most of Google Fonts; download them and self-host). When the customer wants a specific Google font, that is the font: self-host the same one, no need to ask.
- **Budget:** one self-hosted family (the starters' `AGENTS.md` speed rule), at most two font files (weights) on the first screen. Body text can stay on the system font (`system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`); that is often the best choice for speed and still looks intentional next to a strong display face.
- **A real scale:** a small set of sizes with clear steps (`clamp()` for headings), intentional weights and letter-spacing. When a headline is the hero, make the type treatment itself the design (size, weight, width, tight leading, how it breaks into lines), not a neutral box for the words.
- **Reading:** lines under about 75 characters, body at least 16px on phones (17–18px often reads better), more line-height for a serif body than a sans body.

## 5. Color and contrast

- Build from the brand colors when they exist; otherwise from the business's world (the wood of the workshop, the ocean of the surf school, the tile of the restaurant). Name each color by its role.
- **Contrast is not optional:** WCAG AA, 4.5:1 for body text and 3:1 for large text and for buttons against their background. Check the accent on the background and the button text on the accent.
- One accent used for the main action, so the eye finds it. If everything is accent, nothing is.
- **Light, dark or both: ask, do not assume.** Offer the four options in one line each (light only; dark only; follows the visitor's device; plus a switch in the header) and recommend the one that fits the business and its photos (food and skin read best on light; a studio, a night venue or a game may be dark by nature). The answer goes in `theme` in `src/site.ts`. One excellent palette beats two average ones: when the customer wants both, design the dark one on purpose (its own background, text and accent, checked for AA again; never the light one inverted) under `:root[data-theme="dark"]` in `Base.astro`, and look at every section in both before showing it.

## 6. Layout

- **The first screen** opens with the most characteristic thing of this business, in the form that fits it: a headline, a photograph, the product itself, a map, a price, a short video embed (never a video file in the build). The main action is visible without scrolling on a phone.
- **Structure is information.** Borders, numbers, dividers and labels must encode something about the content, not decorate it. Group what belongs together; vary the rhythm between sections (full-bleed image, narrow text column, a dense list) instead of stacking identical bands.
- **Mobile first:** design the 375px layout first, then let it grow. Tap targets at least 44px. No horizontal scroll. The floating WhatsApp button must not cover the main action.
- **Landing starter:** keep the section components (`src/components/landing/`) and their slots, but restyle and reorder them, drop the ones the business does not need and change their inner layout. The section list is a menu, not a mandatory order.
- **CSS:** keep selector specificity flat (one class per element, tokens from `Base.astro`), so section padding and button styles do not cancel each other out.

## 7. Images

- Real photos of the business, its product, its place and its people, uploaded with `oltia images upload <file>` at the width they are shown, `width` and `height` always set, the first screen's image never `loading="lazy"`.
- Art-direct them: consistent crop, light and treatment across the page. One great photo full width beats six small ones in a grid.
- Never invent proof: no AI-generated "customer" faces, no fake logos of clients, no screenshots of reviews that do not exist (CDC and Oltia's abuse policy).
- Decorative images get `alt=""`; images that carry content get a real `alt`.

## 8. Words are design

Copy can make a page feel as templated as its layout. Write in the language of the site's audience (ask the customer once if it is not clear), from the visitor's side, in plain words.

- Say what the business does, for whom, where, and what happens next. Specific beats clever: "Conserto de iPhone no mesmo dia, no Centro de Floripa" beats "Tecnologia que transforma".
- A button says exactly what happens: "Agendar pelo WhatsApp", "Comprar por R$ 97", not "Saiba mais" or "Enviar". The same action keeps the same name on the whole page and on `/thank-you`.
- Sentence case, active voice, no filler, no hype. Every claim is one the owner can prove; no invented numbers, testimonials, scarcity or deadlines.
- Errors and empty states say what happened and what to do, in the site's voice.

## 9. Keep what Oltia relies on

Restyle freely; never remove or break these:

- `<OltiaHead />` in `<head>`, the `src/components/oltia/` components, exactly one `<h1>` per page, headings in order (`oltia-seo`).
- `data-oltia-ab` slots and `data-oltia-event` attributes (`cta_click`, `begin_checkout`, `contact`, `generate_lead`). Moving an element keeps its attributes.
- The consent banner (`.oltia-consent`) stays visible and usable over your design, and the footer keeps `<button type="button" data-oltia-consent-open>`. Style it to match; never hide it.
- The floating WhatsApp button stays the only sticky element (`oltia-conversion`).
- Visible keyboard focus on every link, button and field; `prefers-reduced-motion` respected; text readable at 200% zoom.
- **By default, motion is CSS** with no client JavaScript framework, animation or UI library and no icon font: one orchestrated moment (a page-load sequence or one reveal) lands better than effects on every section. Motion that answers the visitor (opening the FAQ, sending the form) is welcome when it shows what changed. Inline SVG for the few icons the page needs. When the customer asks for richer motion (scroll animations, an animation library, Lottie, 3D), build it: load the script only on the page that uses it, after the first screen is visible, keep a still version under `prefers-reduced-motion`, and check `oltia perf` (and `--budget ads` on an ad page) before publishing; tell the customer the result in plain numbers.

## 10. Build, look, cut, measure

1. Build to the plan. Then **look at it**: `npm run build`, `oltia preview --local` in the background, then `oltia screenshot --url http://localhost:4322/` and `--mobile`, and read the PNGs yourself before anyone else sees them.
2. **Critique against the plan and section 3.** Is the memorable thing actually memorable? Did a default sneak back in? Does it pass the swap test? Then remove one accessory: the decoration that serves nothing.
3. **Measure:** against the same local preview, `oltia perf --url http://localhost:4322/` (add `--budget ads` for a page that will receive ad traffic) and `oltia seo`. A font, image or effect that turns a metric `poor` goes, however nice it looks.
4. Show the customer desktop and mobile screenshots (a preview link only if they ask for one), explain the choices in two or three sentences (why this palette, this type, this first screen), and publish only after their OK.
5. Update `DESIGN.md` with what changed.

---

Adapted from the `frontend-design` skill by Anthropic (Apache License 2.0, full text in `LICENSE.txt` in this folder). Changes: rewritten for static Astro sites on Oltia (speed budget, self-hosted fonts only, no client JS framework, Oltia slots, events and consent banner kept), customer approval and `DESIGN.md`, Brazilian small-business and campaign pages, and an explicit ban on the generic SaaS and template look.
