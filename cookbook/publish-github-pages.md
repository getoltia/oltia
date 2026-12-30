# 3. Publish on GitHub Pages

- **You need:** the `index.html` from [recipe 1](create-site-claude-code.md), a GitHub account and the [GitHub CLI](https://cli.github.com)
- **Cost:** free
- **Do not use it for:** an online business or a store. GitHub does not allow it

## 1. Sign in

```sh
gh auth login
```

## 2. Paste into Claude Code

```text
Publish this site on GitHub Pages using gh.
Create a public repository called my-site, with only the site's files.
Before the push, confirm there is no password, key or .env file.
Turn on Pages on the main branch, root folder, and give me the address.
```

On the free plan the repository has to be public: anyone can see the code.

## 3. Check

Open `https://YOUR-USER.github.io/my-site/`. It can take up to 10 minutes.

## To update

```text
Commit and push the changes.
```

## Something wrong?

| Problem | Do this |
|---|---|
| 404 after 10 minutes | In the repository: **Settings → Pages → Source: Deploy from a branch → main, / (root) → Save** |
| Images are missing | Ask: "use relative paths for the images" |

Source: [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
