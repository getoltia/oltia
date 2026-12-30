# 2. Publish with Claude

- **You need:** the `index.html` from [recipe 1](create-site-claude-code.md) and a Pro, Max, Ultra, Team or Enterprise plan, signed in with claude.ai (`/login`). An API key does not work
- **Cost:** included in the plan
- **Do not use it for:** pages with a form that sends data

## 1. Paste into Claude Code

```text
Publish index.html as an artifact and give me the link.
Embed the images in the file.
```

## 2. Open it to other people

The page starts private.

1. Open the link in the browser.
2. Click **Share**, at the top.
3. Choose public access, which opens it to anyone with the link.

## 3. Check

Open the link in a private window. It should load without signing in.

## Something wrong?

| Problem | Do this |
|---|---|
| Only you can open it | Repeat step 2 |
| No public option | Off by default on Team and Enterprise. An owner turns it on in **Organization settings → Artifacts → External sharing** |
| Images are missing | Ask: "embed the images in the file and publish again" |
| The form does not send | An artifact cannot talk to other servers. Use [Oltia](publish-oltia.md) or a WhatsApp link |

Source: [Artifacts in Claude Code](https://code.claude.com/docs/en/artifacts)
