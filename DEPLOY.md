# Deployment Guide — AISec AI Risk Assessment

This app is a single static file (`index.html`). Hosting is free; payments go through a
**Stripe Payment Link** (no backend needed) that pays out to your bank account.

## Overview of the flow

```
User answers free questions → free report → clicks "Unlock $3.99"
  → Stripe hosted checkout (Stripe collects the card)
  → Stripe deposits the money into your bank account
  → Stripe redirects back to your site with ?paid=1
  → app restores their answers and unlocks the paid questions
```

> Note: the unlock is enforced client-side. A technical user could append `?paid=1` to skip
> paying. For a $3.99 product this is an acceptable launch trade-off; harden with a serverless
> webhook later if abuse appears.

---

## Step 1 — Set up Stripe (get paid to your bank)

1. Create an account at https://stripe.com and complete **business/identity + bank details**
   (this is what enables payouts to your account).
2. Dashboard → **Product catalog** → add a product: name "Full AI Risk Report", price **$3.99**,
   one-time.
3. Dashboard → **Payment Links** → create a link for that product.
4. Under the link's **"After payment"** setting, choose **"Redirect customers to your website"**
   and enter your site URL with the return flag:
   `https://YOURDOMAIN.com/?paid=1`
   (use your Netlify URL if you don't have a domain yet, e.g. `https://your-app.netlify.app/?paid=1`)
5. Copy the Payment Link URL (looks like `https://buy.stripe.com/xxxxxxxx`).

## Step 2 — Put the link in the app

In `index.html`, find:

```js
const STRIPE_PAYMENT_LINK = '';
```

Paste your link:

```js
const STRIPE_PAYMENT_LINK = 'https://buy.stripe.com/xxxxxxxx';
```

That's it — the "Pay $3.99 & unlock" button now goes to real Stripe checkout, and the demo notice
in the modal hides automatically. (Leave it `''` to keep the free demo behavior.)

## Step 3 — Deploy to Netlify (free)

**Option A — drag & drop (fastest):**
1. Go to https://app.netlify.com → "Add new site" → "Deploy manually".
2. Drag the project folder (the one containing `index.html`) onto the page.
3. You get a live URL like `https://random-name.netlify.app`.

**Option B — connect GitHub (auto-deploy on every push):**
1. Netlify → "Add new site" → "Import from Git" → pick this repo.
2. Build command: *(leave empty)* · Publish directory: `/` (root).
3. Every `git push` now redeploys automatically.

## Step 4 — Custom domain (recommended for a paid product)

1. Buy a domain (~$10–15/yr) at Namecheap, Cloudflare, or Porkbun (e.g. `airiskcheck.com`).
2. Netlify → Site → **Domain management** → "Add custom domain" → follow the DNS steps.
   Netlify provisions free HTTPS automatically.
3. **Important:** update the Stripe Payment Link's redirect (Step 1.4) to your real domain
   `https://airiskcheck.com/?paid=1`.

---

## Costs summary

| Item | Cost |
|------|------|
| Netlify hosting | Free |
| Domain (optional) | ~$10–15 / year |
| Stripe | No monthly fee · ~2.9% + $0.30 per sale (you net ~$3.57 on $3.99) |

## Taxes / legal (do before scaling)

- With Stripe you are the merchant — **you are responsible for sales tax / VAT** where required.
  If you sell internationally and want that handled for you, consider a merchant-of-record
  (Lemon Squeezy / Paddle) instead.
- Add a short **Terms** and **Privacy** note to the page before taking real money.
- The assessment content mirrors public frameworks — have someone review branding/wording.

## Testing before going live

- Use Stripe **Test mode** first: it gives test Payment Links and test card `4242 4242 4242 4242`.
- Confirm the redirect returns to `.../?paid=1` and the paid questions unlock.
- Switch the link to the **live** one when ready.
