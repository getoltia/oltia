# 1. Create a site with Claude Code

- **You need:** a paid Claude plan (Pro is US$20 a month) or a Console account
- **You get:** an `index.html` ready to publish

## 1. Install

macOS, Linux or WSL:

```sh
curl -fsSL https://claude.ai/install.sh | bash
```

Windows (PowerShell):

```powershell
irm https://claude.ai/install.ps1 | iex
```

## 2. Open a folder

In a new terminal:

```sh
mkdir my-site
cd my-site
claude
```

Sign in when the browser opens.

## 3. Install the design skill

Inside Claude Code:

```text
/plugin install frontend-design@claude-plugins-official
```

If it asks, run `/reload-plugins`.

## 4. Paste this, with your details

```text
Create a website for [BUSINESS], in [CITY].
Audience: [WHO IT IS FOR].
Main action: [WHAT THE VISITOR SHOULD DO].
Sections: intro, services, how it works, questions, contact.

A single index.html, with CSS and JavaScript inside. No framework.
It must work well on a phone.
Use the frontend-design skill.
Do not invent phone numbers, prices or testimonials: write [FILL IN].
Show me the plan first. Only write code after my ok.
```

## 5. Check

```text
Open index.html in my browser.
List what is still [FILL IN], broken links, and any password or key in the code.
```

**Next:** publish with [Claude](publish-claude-artifact.md), [GitHub Pages](publish-github-pages.md), [Vercel](publish-vercel.md) or [Oltia](publish-oltia.md).

Source: [Claude Code setup](https://code.claude.com/docs/en/setup)
