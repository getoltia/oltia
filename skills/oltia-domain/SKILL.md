---
name: oltia-domain
description: Connect the user's own domain (e.g. www.example.com) to their Oltia site — which name to use, step-by-step DNS records for their DNS host (Registro.br, Cloudflare, GoDaddy, Hostinger…), verification, HTTPS, main address. Use when the user wants their site on their own domain, asks why the domain does not work yet, or wants to change or remove it.
---

# Custom domain on Oltia

The site already answers on `https://<slug>.<sites domain>`. A custom domain adds the user's own address; HTTPS is automatic. Oltia does not sell domains: the user must already own one.

Custom domains are part of the plan: each plan includes a number of them (`oltia doctor` shows "N of M custom domains"). `plan_required` means the plan has none, `limit_reached` that all are in use: tell the user, do not retry.

## 1. Look before adding

```bash
oltia domains check example.com
```
(MCP: `check_domain {projectId, hostname}`.) Changes nothing. It answers:
- `plan`: whether custom domains are in the plan and how many are left.
- `dns.dnsHost`: who answers the domain's DNS (Registro.br, Cloudflare, GoDaddy, Hostinger, HostGator, Locaweb…), its `panel` URL and the `steps` to reach the record editor; `apex` = it can point the domain itself (no www) at the site; `redirect` = it can forward the bare domain to www.
- `dns.findings`: what is wrong now, each with the exact fix. `next`: the first thing to do.

Use it to decide the name with the user:
- The bare domain (`example.com`) works only where `dnsHost.apex` is true (Cloudflare, Namecheap, Vercel…). Elsewhere connect `www.example.com`; if `dnsHost.redirect` is true, the user can also forward the bare domain to www in that panel.
- **Registro.br** (most `.com.br`) can do neither: connect www. If the user wants the address without www too, the way is moving the domain's DNS to Cloudflare (free), then adding the bare domain as well. Never promise that the bare domain works on Registro.br's own DNS.
- `no_nameservers`: the domain is not registered or expired: the user checks it at the registrar first.

## 2. Add it

```bash
oltia domains add www.example.com
```
(MCP: `add_domain {projectId, hostname, confirm: true}`.) The answer has `records` and `dns`:

| type | name | value | why |
|---|---|---|---|
| TXT | `_oltia.www.example.com` | `oltia-verify=…` | proves the user owns the domain |
| CNAME | `www.example.com` | `<slug>.<sites domain>` | sends visitors to the site |

Walk the user through it in their language with `dns.dnsHost`: open `panel`, follow `steps`, create each record, read `note` (e.g. Cloudflare: "DNS only", grey cloud; Wix: edit the existing www record). Most panels want the name without the domain (`_oltia.www`, `www`). If `dns.findings` says the name already points elsewhere (`cname_other`, `a_records`), the old record must be edited or deleted, not duplicated.

## 3. Verify

```bash
oltia domains verify www.example.com
```
(MCP: `verify_domain {domainId, confirm: true}`.) `verified: true|false`, `checks`, `dns.findings` and `hint`. The findings name the usual mistakes exactly:
- `txt_missing` / `cname_missing`: not visible yet. DNS can take minutes (rarely hours); Oltia re-checks every 5 minutes for 72 hours, so the user may simply wait.
- `txt_doubled` / `cname_doubled`: the panel appended the domain again (`www.example.com.example.com`): rename the record to the short name.
- `txt_mismatch`: an old code: replace the value.
- `cname_other` / `a_records`: the name still points to the old host: edit or delete that record.
- `certificate: "pending"`: ownership is fine, HTTPS is being issued: verify again in a few minutes.
- `status: "failed"`: 72 hours passed: `oltia domains remove … --confirm …` and add it again.

Don't loop on `verify`: if the records are right, Oltia re-checks on its own; tell the user it can take a while. `oltia domains check <hostname>` shows the same diagnosis any time later, e.g. when the user asks "why doesn't my domain work?".

The first verified domain becomes the **main address** (search engines, RSS, sitemap). Change it with `oltia domains primary <hostname>` (MCP `set_primary_domain`).

## 4. Confirm

Open `https://www.example.com` and check the site loads. Report the address to the user.

## Errors

| code | meaning |
|---|---|
| `invalid_domain` | not a public hostname (IP, `.local`, a platform address…): ask for the real domain |
| `domain_taken` | already connected to some site; if it is the user's, remove it there first |
| `plan_required` | the plan has no custom domains (or is not active): tell the user plans are managed on the Oltia platform; no upsell |
| `limit_reached` | all the plan's custom domains are in use: offer to remove one; plans are managed on the platform |
