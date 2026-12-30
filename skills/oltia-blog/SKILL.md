---
name: oltia-blog
description: Write, edit, publish and schedule blog posts on an Oltia site through the Oltia MCP tools or `oltia posts` — posts go live without rebuilding or redeploying the site. Use when the user asks to post on their blog, schedule a post, fix a published post or see what is scheduled.
---

# Blog posts on Oltia

Write for search and AI answers with the `oltia-seo` skill (post = one question, direct answer first).

Posts live in the Oltia CMS (collection `blog`), not in the site's code. The Oltia edge writes them into the site's HTML on every request, so publishing never needs `npm run build` or `oltia deploy`. The site must have been deployed at least once (`oltia-astro-site`) for posts to show.

**Names in English:** URLs, page paths, slugs and form/field names are in English by default; use Portuguese ones only when the user explicitly asks. The page copy follows the audience: if the language of the site's content is not clear, ask the user once.

## Tools (MCP, each change needs `"confirm": true`)

- `list_projects` (filter `status: "active"`) → the site's `projectId`. Or read `projectId` from the site folder's `oltia.json`.
- `create_entry {projectId, title, bodyMarkdown, excerpt?, slug?, coverImage?}` → a **draft** (not visible). `coverImage` = the `path` of one of the site's images (`/_oltia/media/<name>`).
- `publish_entry {entryId}` → live now (appears on the site within seconds).
- `schedule_entry {entryId, publishedAt}` → live at that instant, by itself.
- `update_entry {entryId, ...}` → edits; a published post changes on the site without a deploy.
- `list_entries {projectId, status?}`, `get_entries_summary {projectId}` → what exists, what is scheduled. `list_collections {projectId}` → the collections and their keys.
- `get_entry {entryId}` → one post with its Markdown body. Read it before `update_entry` with `bodyMarkdown`: the body is replaced whole.
- `unpublish_entry {entryId}` → off the site, back to draft. `delete_entry {entryId, confirmName: <slug>}` → erased for good; only when the user asks, and prefer unpublishing.
- `preview_post {entryId}` → a private 24 h link showing the post inside the site's layout before it is public. A picture of it: `oltia screenshot --url <that link> --mobile` or your own browser (`screenshot_site` where the plan includes it).

Same with the CLI, in the site's folder (no MCP needed):
```bash
oltia posts create --title "…" --body-file post.md --excerpt "…" --cover capa.jpg --publish     # live now, with a cover
oltia posts create --title "…" --body-file post.md --at 2026-12-18T09:00:00-03:00   # scheduled
oltia posts publish <slug> [--at …]   ·   oltia posts update <slug> --title … [--cover capa.jpg|none]   ·   oltia posts unpublish <slug>
oltia posts list [--status scheduled] [--collection <key>]
oltia posts show <slug>               # one post with its body (read before --body updates)
oltia posts delete <slug> --confirm <slug>   # erased for good; only when the user asks
oltia posts preview <slug>            # private 24 h link: show the customer before publishing
oltia posts export [--out content]    # every entry back as .md files with frontmatter (backup, git, leaving Oltia)
oltia screenshot --url <preview link> [--mobile]   # a picture of it
```
Other collections (service pages, FAQ, products: `oltia-seo` § Page families) use the same commands with `--collection <key>` and `--data <json|@file>`; MCP `create_entry {collection, data}`.

**Summary box and FAQ on a post:** `--data '{"takeaways":["…","…"],"faq":[{"q":"…","a":"…"}]}'` (MCP `data`). Takeaways (up to 20 short points) show on top of the post; the FAQ (answers in Markdown) shows at its end and is declared as `FAQPage` JSON-LD for search and AI answers. Use real questions; 3-8 is plenty.

**A component inside a post** (a figure drawn in code, a pricing table, a callout): Markdown cannot run the site's code, so the site renders the component as its own page at `src/pages/oltia-components/<name>.astro` (deploy once), and the post has a line with only `::<name>`. The edge puts the component's HTML (with its CSS) there. One page per variant (`report-figure-vendas`, `report-figure-estoque`), or `[name].astro` with `getStaticPaths`. A name the build lacks shows nothing: check the post after publishing. Those pages are never served or listed on their own. Converting MDX posts: keep plain Markdown as is, move each imported component to `oltia-components/` and replace its tag with `::<name>`; frontmatter `faq`/`takeaways` go to `data`, `lang` to `--locale`, the other-language version to `--translation-of`.

A published post's answer includes its `url`. Before the site's first deploy that `url` is `null`: deploy once and the post is at `<site url>/blog/<slug>`.

## Project memory

Before writing for a site, read its notes (`get_project_context`, or `OLTIA.md` / `oltia context` in the project folder): tone, audience and topics the customer chose are kept there. When the customer decides something about the blog (tone, a series, topics to avoid), `update_project_notes` with the revision you read. Posts already log themselves in the changelog.

## Show it before it goes out

Create the post as a **draft** (no `--publish`, no `--at`), then `oltia posts preview <slug>` (MCP `preview_post`) and send the link: it opens on the customer's phone, shows the post exactly as on the site (photos and video included) with a bar saying it is not public yet, and is never indexed. You can also send a picture (`oltia screenshot --url <link> --mobile`). Ask "posso publicar?" (or "agendo para sexta, 25/12, às 9h?") and only then publish or schedule. Skip this only when the customer asked you to publish directly. A fix to an already published post can go straight out; say what changed.

## Writing

- Body in Markdown. Headings from `##` (the page already shows the title as `#`). Plain HTML is sanitized: no scripts, iframes, forms or inline styles.
- **Title up to 60 characters, excerpt (the description) up to 160:** search results cut anything longer. `create_entry`/`update_entry` and `oltia posts create|update` return `seoWarnings` when one is over; when you see it, shorten and update the post, and tell the user.
- **Images:** upload the file, then use the `url` it answers with: `oltia images upload foto.jpg` (prints the Markdown line), or MCP `prepare_image_upload {projectId}` → PUT the raw file to `upload.url` (`curl -T foto.jpg "<url>"`). **Never send an image as base64.** JPEG, PNG, WebP, AVIF or GIF up to 15 MB; no SVG. Oltia drops the photo's metadata (EXIF, GPS) and caps the longest side at 2400 px. Write `![what the picture shows](<url>)`: the description is for blind readers and search, never empty. `list_site_images` / `oltia images list` shows what is there.
- **Video:** never uploaded. Put the YouTube or Vimeo link **alone on its own line** (`https://www.youtube.com/watch?v=…`, `https://youtu.be/…`, `https://vimeo.com/…`) and Oltia shows the player (YouTube's no-cookie player, Vimeo without tracking). A link inside a sentence, or with its own text (`[assista](…)`), stays a link. Other sites' players are not embedded: link to them.
- Give a short `excerpt` (1–2 sentences): it shows in the post list and in the link preview.
- **Cover (the link preview).** When someone pastes the post's link on WhatsApp, Instagram DM, Facebook, LinkedIn, X or Slack, the preview shows a picture, the title and the excerpt. That picture is the post's `coverImage`: upload a photo that represents the post (landscape, **1200×630** is ideal; keep faces and text in the middle, the sides get cropped), then pass its `path` (`--cover capa.jpg` in the CLI uploads it for you). Without a cover Oltia makes a clean card with the post title and the site name (in the site's `seo.brandColor`), so every post has a preview anyway; a real photo gets more clicks. `--cover none` / `coverImage: null` goes back to the card. Never point the cover at an image from another site.
- Photos in the body are made responsive by Oltia (smaller copies, `srcset`, `width`/`height`, lazy loading after the first): just use the `url` the upload gave you, without your own `srcset`.
- The slug comes from the title (cut between words at 80 characters); set `slug` when a shorter URL reads better. The post URL is `/blog/<slug>`.

## Translated posts

Only when the site declares its languages (`oltia seo set --locales pt-BR,en`, see `oltia-seo` § Multilingual sites) and someone can translate properly. Create the other version as its own entry, linked to the original:
```bash
oltia posts create --title "…" --body-file post.en.md --excerpt "…" --locale en --translation-of <original slug> --publish
oltia posts list --locale en
```
MCP: `create_entry {…, locale: "en", translationOf: "<original slug>"}` (or the same `translationKey` on every version). It lives at `/en/blog/<slug>`; slugs are unique per collection **and** language, so the translation may keep the slug or translate it (better for search in that language). Lists on `/en/` pages show only English posts; hreflang between the versions, the English feed (`/en/rss.xml`) and the sitemap are automatic. Without `--locale` a post is in the site's default language. A language not in `seo.locales` is refused.

## Time zones

Users in Brazil think in Brasília time. Send `publishedAt` as ISO 8601 **with offset** `-03:00`, e.g. 9h on 5 March 2027 → `2027-03-05T09:00:00-03:00`. Oltia stores UTC and answers in UTC (`12:00:00.000Z` for that example).

Relative dates are ambiguous: said on a Thursday, "sexta que vem" may mean tomorrow or the Friday after. Work out the calendar date from today's date. If the user is there, ask ("sexta, 18/12, ou sexta, 25/12?"). If not, pick one, schedule it, and say it back as a calendar date with the weekday and the time in Brasília ("agendado para sexta, 25/12, às 9h"), plus how to change it. Flag holidays (25/12, 1/1) and Sundays when the business is closed.

## Verify

After publishing, open `<site url>/blog/<slug>` (or `/blog/`) and confirm the post is there. **Check the link preview** the customer will see on WhatsApp: `curl -s <post url> | grep -E 'og:(title|description|image)'` must show the title, the excerpt and an `og:image` URL that opens (a 1200×630 picture). WhatsApp caches a preview per URL for days: check it before the customer shares the link; a post shared too early keeps its old picture there (share it again with `?v=2` to refresh). A scheduled post is absent until its time: that is expected. Once its time passes, `get_site_activity {projectId}` (or `oltia logs`) shows `cms.entry_went_live` for it.

## Errors

| code | what to do |
|---|---|
| `not_found` | wrong `projectId` or `entryId`: `list_projects`, then `list_entries {projectId}` |
| `validation_error` | a field is wrong (`issues` names it), e.g. `publishedAt` without an offset: resend it with `-03:00`; a `coverImage` that is not one of this site's images: upload it first and pass its `path` |
| `project_suspended` | the site is suspended: stop and tell the user to contact support |
| `forbidden_scope` | the key lacks `content:write`: ask the user for a new key (`oltia-onboarding`) |
| `invalid_image` | not a JPEG/PNG/WebP/AVIF/GIF, an SVG, or over 15 MB: convert or compress it; for video, use a YouTube/Vimeo link instead |
