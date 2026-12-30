# 4. Publish on Vercel

- **You need:** the `index.html` from [recipe 1](create-site-claude-code.md), a Vercel account and Node.js 22 or newer
- **Cost:** free on Hobby, only for personal, non-commercial use. A site that sells needs Pro (US$20 a month)

## 1. Install and sign in

```sh
npm i -g vercel
vercel login
```

## 2. Paste into Claude Code

```text
Publish this folder on Vercel with the CLI and give me the address.
Before that, confirm there is no password, key or .env file in it.
```

## 3. Check

Open the address on your phone.

## To update

```text
Publish the new version to production with vercel --prod.
```

Without `--prod`, Vercel creates a preview and the live site does not change.

Sources: [Vercel CLI](https://vercel.com/docs/cli/deploy) · [Hobby plan](https://vercel.com/docs/plans/hobby) · [Terms](https://vercel.com/legal/terms)
