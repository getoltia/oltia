# Oltia: skills and recipes

Build and publish websites with your own AI agent (Claude Code, Codex and others). [Português](#português)

- **[Cookbook](cookbook/README.md):** short recipes. Do this, paste that, check here. Most of them do not need Oltia.
- **[Skills](#skills):** 15 skills that teach your agent to build, publish and measure sites on [Oltia](https://getoltia.com).

## Install the skills

**Claude Code**, inside a session:

```text
/plugin marketplace add getoltia/oltia
/plugin install oltia@getoltia
```

If the skills do not show up, run `/reload-plugins`.

**Codex:**

```sh
git clone https://github.com/getoltia/oltia.git
mkdir -p ~/.agents/skills
cp -r oltia/skills/* ~/.agents/skills/
```

**Other agents:** clone the repository and ask the agent to read the `SKILL.md` of the task before it starts.

Then ask: "Create a landing page for my business and publish it on Oltia. Show me a preview first."

## Skills

| Skill | What it does |
|---|---|
| [oltia-onboarding](skills/oltia-onboarding/SKILL.md) | Account, connection and first site |
| [oltia-astro-site](skills/oltia-astro-site/SKILL.md) | Build, preview, publish and roll back |
| [oltia-design](skills/oltia-design/SKILL.md) | A look of its own, not the generic AI one |
| [oltia-blog](skills/oltia-blog/SKILL.md) | Write, publish and schedule posts |
| [oltia-seo](skills/oltia-seo/SKILL.md) | Google and AI answers |
| [oltia-domain](skills/oltia-domain/SKILL.md) | Your own domain with HTTPS |
| [oltia-forms](skills/oltia-forms/SKILL.md) | Forms and leads without a backend |
| [oltia-quiz](skills/oltia-quiz/SKILL.md) | A quiz that ends in a lead |
| [oltia-email](skills/oltia-email/SKILL.md) | Form e-mails through your own provider |
| [oltia-conversion](skills/oltia-conversion/SKILL.md) | Popups, offer bars and coupons |
| [oltia-funnels](skills/oltia-funnels/SKILL.md) | Plan and build a sales funnel |
| [oltia-campaigns](skills/oltia-campaigns/SKILL.md) | Coupon campaigns with real dates |
| [oltia-influencer](skills/oltia-influencer/SKILL.md) | Links and pages per influencer |
| [oltia-analytics](skills/oltia-analytics/SKILL.md) | Analytics, pixels and consent |
| [oltia-ab-testing](skills/oltia-ab-testing/SKILL.md) | A/B tests on pages and posts |

## Português

Crie e publique sites com o seu próprio agente de IA.

- **[Receitas](cookbook/pt-BR/README.md):** passo a passo curto. Faça isto, cole aquilo, confira aqui. A maioria não precisa da Oltia.
- **Skills:** use os mesmos comandos de instalação acima. Depois peça: "Crie uma página para o meu negócio e publique na Oltia. Me mostre uma prévia antes."

Manual: https://getoltia.com/manual/

## License

[MIT](LICENSE), except `skills/oltia-design`, adapted from Anthropic's `frontend-design` skill and licensed under [Apache 2.0](skills/oltia-design/LICENSE.txt).
