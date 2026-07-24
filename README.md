# AI Risk Self-Assessment

A simple, single-page web app that helps an organization understand the **security risks** in how it
builds and uses Generative AI. Answer a short questionnaire and get back a risk report — the relevant
risks, an overall exposure score, and the controls that help mitigate them.

Inspired by the concept of Google's SAIF Risk Self-Assessment, with reworded questions and a
**freemium** model.

## Freemium model

| Tier | Questions | Report |
|------|-----------|--------|
| **Free** | 6 | Overall exposure score + list of relevant risk names |
| **Full ($3.99)** | 13 | Everything above, plus detailed risk descriptions, recommended mitigation controls, and *why* each risk applies to you |

> ⚠️ **Payment is mocked.** The "Unlock full report – $3.99" button simulates a purchase to reveal
> the paid section. No real charge is made and there is no payment processor wired up. Gating is
> client-side only — it validates the idea, it is not a real paywall.

## How it works

- **One file**, `index.html` — HTML, CSS, and vanilla JavaScript. No backend, no build step, no
  dependencies.
- Questions and the risk taxonomy live in the `QUESTIONS` and `RISKS` arrays in the `<script>`.
- Each protective question scores **No** (full weight) or **Not sure** (half weight) toward the
  risks it maps to. Answering **Yes** to "do you build AI agents?" enables the agent-specific risks
  (e.g. Rogue Actions).
- The overall score is `triggered weight / max weight` → **Low / Medium / High**.

## Run it

Just open the file — it works from `file://`:

```
# double-click index.html, or:
start index.html      # Windows
```

Or serve it statically (also works on GitHub Pages / Netlify):

```
python -m http.server 8000
# then open http://localhost:8000
```

## Customizing

- **Questions** — edit the `QUESTIONS` array (`tier: 'free' | 'paid'`).
- **Risks & mitigations** — edit the `RISKS` array; `triggers` maps a risk to the question IDs that
  surface it. `agentGated` risks only apply when the user builds agents; `agentAmplified` risks get
  extra weight when they do.
- **Price / tiers** — search for `$3.99` and the tier labels in `index.html`.

## Next steps (not built yet)

- Wire real payments (Stripe Checkout / Payment Link) and move the paid-content gate server-side.
- Persist progress (`sessionStorage`) and add a shareable report link.
