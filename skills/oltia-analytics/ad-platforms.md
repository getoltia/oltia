# Ad platforms on Oltia

What to ask the person who runs the ads (the gestor de tráfego), where they find each value, and how to test. Ad managers change their menus; if a path moved, ask them to search the platform's help for the named item. Tokens and keys are secrets: have the user paste them into `oltia conversions secret <provider> <field> --stdin`, never in the chat if avoidable.

## Browser tags (`update_analytics` / `oltia analytics set`)

| Platform | Provider | Ask for | Where |
|---|---|---|---|
| Google Ads | `googleAds` | `conversionId` (`AW-…`) and, per conversion, its **label**; `enhancedConversions: true` if they use enhanced conversions | Google Ads → Goals → Conversions → the action → Tag setup → "Use Google tag": `send_to: 'AW-123456789/AbC-D_efG'` (id before the slash, label after) |
| Microsoft Advertising | `microsoftAds` | UET `tagId` (digits); `enhancedConversions: true` optional | Microsoft Advertising → Tools → Conversion tracking → UET tag |
| TikTok | `tiktokPixel` | `pixelCode` | TikTok Ads Manager → Tools → Events Manager → the pixel → ID |
| LinkedIn | `linkedinInsight` | `partnerId` and, per event-specific conversion, its `conversionId` | Campaign Manager → Data → Insight Tag (partner id); Conversions → the conversion (id in the URL) |
| Pinterest | `pinterestTag` | `tagId` | Pinterest Ads → Conversions → Tag manager |
| Snapchat | `snapPixel` | `pixelId` (UUID) | Snapchat Ads Manager → Events Manager → the pixel |
| X | `xPixel` | `pixelId` and, per conversion, the **event id** `tw-<pixel>-<event>` | X Ads → Tools → Events Manager → the pixel / the event |
| Reddit | `redditPixel` | `pixelId` (`a2_…` / `t2_…`) | Reddit Ads → Events Manager → the pixel |
| ChatGPT Ads | `openaiPixel` | `pixelId` | ChatGPT Ads Manager → Conversions → the data source |

Mappings go in `--json` / MCP as arrays: `googleAds.conversions: [{ event: "generate_lead", label: "…" }]`, `linkedinInsight.conversions: [{ event, conversionId }]`, `xPixel.conversions: [{ event, eventId }]`.

## Server side (`update_conversions` / `oltia conversions`)

| Provider | Secret (`oltia conversions secret …`) | Also needs | Where the secret is | Test |
|---|---|---|---|---|
| `microsoftAds` | `apiToken` | `microsoftAds` tag | the UET tag → edit → Use Conversions API → Copy token | no test tool: send a real lead, check the goal |
| `tiktok` | `accessToken` | `tiktokPixel` | Events Manager → the pixel → Settings → Events API → Generate Access Token | `--test-code TEST…` from Test events |
| `linkedin` | `accessToken` | `--linkedin-conversion <rule id>` (a rule set to Conversions API) | Campaign Manager → Data → Signals Manager → Direct API → Generate access token (copy once) | no test tool |
| `pinterest` | `accessToken` | `pinterestTag`, `--pinterest-account <ad account id>` | Ads Manager → Conversions → Set up API → Generate new token | automatic (`?test=true`) |
| `snap` | `accessToken` | `snapPixel` | Ads Manager → Business Details → Conversions API Tokens | automatic (validate) |
| `x` | `pixelToken` | `xPixel` and the lead event (`--x-event` or the `generate_lead` mapping) | Events Manager → Install Pixel → Manual → Conversion API → Generate access token | no test tool |
| `reddit` *(experimental)* | `accessToken` | `redditPixel`, `--reddit-account <ad account id>` | Events Manager → Conversions API → Generate Access Token | automatic (test mode) |
| `openai` | `apiKey` | `openaiPixel` | ChatGPT Ads Manager → Conversions → Conversions API | automatic (validate only) |

Every provider sends only leads with the consent the site recorded (with `consent.mode: "none"` there is no banner: consent counts as given and the customer answers for obtaining it), never preview leads, with e-mail/phone/name SHA-256 hashed with that platform's rules. Each lead's outcome per provider is in `list_form_submissions` → `conversions`.

## Privacy policy

Name the platforms in use in the site's `/privacy` page: "usamos pixels de anúncio (por exemplo Google Ads, TikTok, LinkedIn) com o seu consentimento e enviamos os dados do formulário, com e-mail e telefone criptografados (hash), a essas plataformas para medir nossos anúncios".
