# Analytics providers on Oltia

What each one is, what it costs the visitor (cookies), and where the user finds the ID. Provider dashboards change; if a path below moved, ask the user to search the provider's help for the named ID.

| Provider | Field | Cookies | Where the ID is |
|---|---|---|---|
| Google Analytics 4 (`ga4`) | `measurementId` `G-XXXXXXXXXX` | yes → after consent | analytics.google.com → Admin → Data streams → the web stream → Measurement ID |
| Google Tag Manager (`gtm`) | `containerId` `GTM-XXXXXXX` | yes → after consent | tagmanager.google.com → the container ID next to its name |
| Umami (`umami`) | `websiteId` (UUID), `scriptUrl` if self-hosted | no | Umami → Settings → Websites → Edit → Website ID; self-hosted: `https://<their host>/script.js` |
| Plausible (`plausible`) | `scriptUrl` or `domain` | no | Plausible → the site → Site installation: newer sites show a site-specific script (`https://plausible.io/js/pa-….js`): pass it as `scriptUrl`. Older sites: the `domain` as added in Plausible (+ `scriptUrl` when self-hosted) |
| PostHog (`posthog`) | `projectKey` `phc_…`, `apiHost`, `sessionReplay`, `relay` | yes → after consent | PostHog → Project settings → Project API key; EU cloud: `apiHost: https://eu.i.posthog.com`; session replay off unless the user asks. `relay: true` (PostHog Cloud only) sends PostHog through the site's own address (`/_oltia/ph`), so ad blockers drop fewer events: offer it in one line, recommend it, and turn it on only if the user says yes. It replaces a hand-made proxy (a Pages Function or Worker for PostHog): remove that from the site. Oltia keeps nothing from these requests, and they count towards the plan's requests |
| Meta Pixel (`metaPixel`) | `pixelId` (digits) | yes → after consent | Meta Events Manager → Data sources → the pixel → ID |
| Microsoft Clarity (`clarity`) | `projectId` | yes → after consent | clarity.microsoft.com → the project → Settings → Overview → Project ID |

## How events map

Every enabled event goes to every provider that is loaded:

- GA4: `gtag('event', name, props)`; GTM: `dataLayer.push({event: name, …props})`, so GTM triggers can use the same names.
- Umami: `umami.track(name, props)`; Plausible: custom event `name` with props (in Plausible, add the event names as goals to see them).
- PostHog: `posthog.capture(name, props)`.
- Meta Pixel: standard events where they exist (`generate_lead`/`newsletter_signup` → Lead, `contact`/WhatsApp/e-mail/phone clicks → Contact, `sign_up` → CompleteRegistration, `search` → Search, `begin_checkout` → InitiateCheckout, `schedule` → Schedule, `post_view` → ViewContent); everything else as a custom event.
- Clarity: `clarity('event', name)` (shows as a custom tag to filter recordings).

Page views are counted natively by every provider.

## LGPD notes for the user

- Cookies and identifiers need the visitor's consent; Oltia's banner handles it and remembers the choice in the browser.
- Umami and Plausible store no cookies and no personal data, which is why they may count before a choice (switch off with `consent.cookielessWithoutConsent: false`).
- The privacy policy should name the tools in use. Oltia stores none of this data; the providers do, under the user's account.
