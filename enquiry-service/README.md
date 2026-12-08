# AK Kinetix enquiry service

A small private service that sits behind the website. Customers never see it. For every quote
request, AOG request, supplier registration or chat hand-off it:

1. checks the visitor has proved they own their email (Google sign-in or a 6-digit email code),
2. blocks throwaway email addresses, limits how often one person or connection can send, and flags
   free-mail addresses, mismatched emails and sanctioned-country traffic for a compliance check,
3. asks an AI assistant for a 3-line brief (what's wanted, urgency, what's missing). The assistant
   never adds prices, availability, terms or supplier names,
4. sends the enquiry to the desk's WhatsApp with name, verified email, company, phone and the item
   list, and emails a copy to sales@akkinetix.com so nothing is lost.

It runs free on Cloudflare Workers (100,000 requests a day on the free plan).

## Accounts you need (all have free tiers)

| What | Why | Where |
| --- | --- | --- |
| Cloudflare | Runs this service | dash.cloudflare.com |
| Resend | Sends verification codes and desk email copies (3,000 emails a month free). Verify akkinetix.com there so codes come from your own domain. | resend.com |
| WhatsApp sender, pick one | Sends each enquiry to the desk's WhatsApp | see below |
| Google Cloud (optional) | "Continue with Google" button | console.cloud.google.com |
| Anthropic API (optional) | AI summary at the top of each message (a fraction of a cent per enquiry) | console.anthropic.com |

**WhatsApp options**
- **Meta WhatsApp Cloud API (recommended for a business).** Official and reliable. Needs a Meta
  Business account and a phone number for the sender, which can't be the desk's own number. Messages to the desk need an approved
  "utility" message template with three variables (type and reference, sender, details).
  Set `WHATSAPP_PROVIDER = "meta"` and secrets `WA_TOKEN`, `WA_PHONE_NUMBER_ID`, `WA_TEMPLATE`.
- **CallMeBot (quickest, free).** Sends notifications to your own WhatsApp number in two minutes.
  An unofficial personal-use service, so good for a start, not for heavy use.
  Set `WHATSAPP_PROVIDER = "callmebot"` and secret `CALLMEBOT_KEY`.

## Deploy

```bash
cd worker
npx wrangler login                        # opens Cloudflare in your browser
npx wrangler kv namespace create KV       # paste the printed id into wrangler.toml
npx wrangler secret put TOKEN_SECRET      # any long random string
npx wrangler secret put RESEND_API_KEY
npx wrangler secret put WA_TOKEN          # or CALLMEBOT_KEY
npx wrangler secret put WA_PHONE_NUMBER_ID
npx wrangler secret put WA_TEMPLATE
npx wrangler secret put ANTHROPIC_API_KEY # optional
npx wrangler deploy                       # prints https://akx-enquiries.<you>.workers.dev
```

Then in the website's `src/company.js` set:

```js
backend: { endpoint: 'https://akx-enquiries.<you>.workers.dev', googleClientId: '' },
```

Rebuild and publish. From then on every request needs a verified email and goes straight to WhatsApp;
until `endpoint` is set the site keeps the WhatsApp/email buttons.

To test before switching the live site, open
`https://rlikhith02.github.io/akkinetix-website/?api=https://akx-enquiries.<you>.workers.dev#rfq`.

**Google sign-in (optional):** in Google Cloud create an OAuth client ID of type "Web application",
add `https://rlikhith02.github.io` (and later `https://akkinetix.com`) as authorised JavaScript
origins, then put the ID in both `company.js` (`googleClientId`) and `wrangler.toml` (`GOOGLE_CLIENT_ID`).
Without it, visitors verify with an emailed code, which works for any company email.

## Notes
- Verification proves email ownership, not that a company is legitimate: keep the KYC and
  sanctions checks before quoting.
- Keys live only in Cloudflare secrets. Never put them in the website code.
- Logs: `npx wrangler tail` shows live requests and any delivery errors.
