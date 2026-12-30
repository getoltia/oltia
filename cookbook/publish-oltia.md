# 5. Publish on Oltia

- **You need:** the `index.html` from [recipe 1](create-site-claude-code.md), an e-mail address and Node.js 22 or newer
- **Cost:** free preview, no card, online for 72 hours. Going live needs a [paid plan](https://app.getoltia.com/plans)
- **Use it for:** a business site with forms, a blog and your own domain

## 1. Install the skills

Inside Claude Code:

```text
/plugin marketplace add getoltia/oltia
/plugin install oltia@getoltia
```

If it asks, run `/reload-plugins`.

## 2. Paste into Claude Code

Oltia publishes Astro sites. The agent converts your page.

```text
Create my Oltia account with the code sent to my e-mail.
Show me the terms and wait for me to accept them.
Create a new site from the landing template, in an empty subfolder.
Rebuild the look of my index.html in it.
Add a contact form with name and WhatsApp.
Send me a preview. Only publish after my ok.
```

## 3. Check the preview

Open the link on your phone. On the test plan an Oltia notice shows first: press the button to continue. Then send a test through the form.

## 4. Publish

With a paid plan active, tell the agent:

```text
You can publish.
```

## 5. Your domain

```text
Connect my domain www.YOURDOMAIN.com and tell me which DNS records to create.
```

## Something wrong?

Ask: "run `oltia doctor` and fix what it shows".

More: [Oltia manual](https://getoltia.com/en/manual/)
