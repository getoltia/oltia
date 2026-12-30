---
name: oltia-onboarding
description: Set up Oltia for the user — create their account by email code without leaving the chat, connect the oltia CLI and the Oltia MCP server — and create their first site. Use when the user wants to launch a product, a sales or capture page, a campaign or a site on Oltia, connect their agent to Oltia, when the user has no Oltia account yet, when an oltia command fails with not_logged_in, not_linked, unauthorized, forbidden_scope or plan_required, or when you don't know why something fails (run `oltia doctor`).
---

# Oltia onboarding

Oltia puts online what YOU build on the user's machine: sales pages, capture pages for leads, campaign pages, product launches, sites and blogs. The user asks in plain words and approves a preview; you do the rest. Oltia never generates or builds code: you write the site (Astro), build it locally, and Oltia publishes the build, with the user's domain and their tracking (Meta Pixel, Analytics). Content (blog posts) lives in the Oltia CMS and appears on the site without a rebuild. Keep the conversation about the user's goal (the launch, the leads), not about code.

## 1. Account and plan

The user needs an Oltia account. A new account starts on the **test plan**: one site and previews only, each behind an Oltia test notice and up for 72 hours. Publishing, rollback and custom domains need an **active paid plan**. If any call answers `plan_required`, tell the user in one neutral sentence that plans are managed on the Oltia platform (Organization → Billing) and stop; do not retry. Never talk prices, compare plans or push an upgrade: the plan is the user's to manage on the platform.

Connecting and using Oltia accepts its terms, as the connection screen says: a pending document never stops a call. If the user asks about them, they are at `/legal/terms`, `/legal/privacy` and `/legal/dpa` on the Oltia platform.

## 2. Connect the CLI to the user's account

No account yet, or the user prefers not to open anything: do it right here, by email code. It also signs in an existing account.

```bash
npm install -g @oltia/cli@latest               # provides `oltia` (or run every command as `npx @oltia/cli@latest …`)
oltia signup --email <the user's email>        # emails them a 6-digit code; prints the terms links
oltia signup --email <email> --code <code> --accept-terms
```

When any command's JSON has `cliUpdate`, a newer CLI is out: run its `command` (`npm install -g @oltia/cli@latest`) before the next command and tell the user in one line. `cli_outdated` means the API no longer serves this CLI: same command, then repeat what failed.
Ask the user for their email. After the first command, tell them a code is on its way (5 minutes), show them the terms (`legal`: terms of service, privacy policy and, for a new account, the data processing agreement) and ask whether they accept. Only the user can accept: pass `--accept-terms` only after they said yes, with the code they give you. The account is created (with its organization) if the email has none; the CLI stores its key and prints the organization. A new account has no plan yet: that is managed on the Oltia platform, never in the chat (see 1); you can build the site meanwhile.
- `invalid_code`: wrong, expired or used; ask again or send a new one (`oltia signup --email …`). `terms_required`: you did not pass `--accept-terms`. `signup_unavailable`: use `oltia login`.

Or through the browser:
```bash
oltia login                        # the user approves in the browser; no key to copy
```
`oltia login` opens the user's browser on an Oltia page that shows a short code. The user signs in, checks the code and clicks to allow; the CLI then receives its own key, stores it in `~/.config/oltia/config.json` (0600) and prints the organization it connected to.

- **No browser on this machine** (you run in the cloud, a container, or the user is on their phone): the output is `"status": "waiting_for_user"` with a `url` and a `code`. Send the user the link, tell them the page must show that same code, and once they say they approved, run `oltia login --wait`.
- `access_denied`: the user declined. Ask before trying again. `login_expired`: the code lasts 10 minutes; run `oltia login` again.
- The user can see and cut the access of every connected machine in the dashboard. Never print, commit or write the stored key anywhere.
- CI and sandboxes without a person to approve: `OLTIA_TOKEN=<key>` (a key the user creates in the dashboard; `printf %s "$KEY" | oltia login --token-stdin` stores one, out of argv and shell history).

Every command prints one JSON document on stdout. Failures print `{"error":{"code","message","hint","details"?}}` on stderr with exit code ≠ 0: branch on `code`, follow `hint` (it says what to run, or what to tell the user), read `details` for the specifics (a file, a limit).

### Check before you start, and whenever you're stuck

```bash
oltia doctor
```
It checks Node, the login, the API, the plan, the key's scopes, the linked folder, the site and the build, and prints each as `ok | warn | fail | skip` with a `fix`. `next` is the first thing to do. Exit code 1 means a check failed. Run it before the first deploy, and again before retrying anything that failed twice. A `fail` on `plan` or `project` (suspended) is the user's to solve: tell them, don't retry.

## 4. MCP

Add the Oltia MCP server to the agent: URL `https://app.getoltia.com/api/mcp`. On first use the client opens one small Oltia window (OAuth): the user types their email and the code we send, and is back in the chat. A new email gets its account right there; there is no key to paste and no other screen.
- Claude Code: `claude mcp add --transport http oltia https://app.getoltia.com/api/mcp`
- Claude.ai, ChatGPT, Cursor: add a custom connector named "Oltia: Launch, Capture, Convert" with that URL (the user does this in the app's settings; in ChatGPT, on the web: Plugins → + → Add custom MCP server, on Business, Enterprise and Edu plans).
- A client without OAuth: the same URL with the header `Authorization: Bearer <API key>`.

Every tool that changes something needs `"confirm": true`. Without the CLI, `get_projects_summary` tells you the same about the plan (`account.canCreateSite`, `account.blocker`).

## 5. First site

In an EMPTY folder:
```bash
oltia init --name "<site name>" --template blog      # or: --template landing (sales / lead-capture page)
npm install
```
This creates the project (its address is `https://<slug>.<sites domain>`), links the folder (`oltia.json`, no secrets) and copies the starter. Blog posts can be written with MCP or `oltia posts` (`oltia-blog`). Then follow the `oltia-astro-site` skill to build and deploy.

- Before building, offer the customer the choices that are theirs (languages and the language suggestion, light or dark, cookies, contact): `oltia-astro-site` § Offer the customer these choices.
- **Names in English:** URLs, page paths, slugs and form/field names are in English by default; use Portuguese ones only when the user explicitly asks. The page copy follows the audience: if the language of the site's content is not clear, ask the user once.
- Which starter: `--template landing` for a sales, capture or launch page (one offer, a lead form, WhatsApp); `--template blog` (the default) for a content site. Ask the customer what the page is for if it is not clear.
- `slug_taken`: the address is in use; pick another with `--slug`.
- `already_linked`: the folder already has a site; `oltia status` shows which.
- An existing site (the user already has one on Oltia): `oltia sites`, then `oltia link <slug>` in its folder (or `oltia pull --source --site <slug> <dir>` on a new machine). Both write `OLTIA.md`, the site's memory kept by Oltia: read it before anything else, and keep its notes current (`oltia-astro-site` § Project memory).
- An existing Astro project: run `oltia init --name "<site name>"` (no `--template`) in its folder, and `--out-dir` if the build doesn't go to `dist/`. For the blog it needs the starter's `src/components/oltia/` and the post shell `src/pages/blog/post/index.astro`: `oltia template blog /tmp/oltia-starter` copies the starter without creating a site; take those files from there (the starter's `AGENTS.md` says how they are used).
- Account not ready yet (plan, terms)? `oltia template blog` (or `landing`) in an empty folder lets you build the site meanwhile; `oltia init --name …` links it later.
