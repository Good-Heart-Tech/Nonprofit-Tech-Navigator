---
description: >-
  Plain-language explanation of the website security settings (security headers) that protect your visitors, and how to turn them on.
icon: sliders
---

# Website Security Settings Explained

Websites can send a few small instructions to browsers that make them much harder to attack. These are called **security headers**. Visitors never see them, but they block common tricks like hijacking your page inside another site or loading malicious code.

The free [Website Health Check](https://webcheck.nonprofittools.org/) counts how many are turned on. Aim for at least four of these five.

| Setting | What it does |
|---|---|
| **Strict-Transport-Security (HSTS)** | Tells browsers to always use the secure address for your site |
| **X-Content-Type-Options** | Stops browsers from guessing file types, which attackers can abuse |
| **Framing protection** (X-Frame-Options or CSP frame-ancestors) | Stops other sites from showing your pages inside theirs to trick visitors into clicking |
| **Referrer-Policy** | Limits what other websites learn about which page a visitor came from |
| **Content-Security-Policy (CSP)** | Controls which code is allowed to run on your pages |

## How to turn them on

**Cloudflare (free plan):**

1. HSTS: go to **SSL/TLS > Edge Certificates > HTTP Strict Transport Security** and enable it. Start with a max age of 6 months. Only do this once HTTPS works everywhere.
2. The others: go to **Rules > Transform Rules > Modify Response Header** and add `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN` and `Referrer-Policy: strict-origin-when-cross-origin`.

**WordPress:** a security plugin or your host's control panel often has a "security headers" option. Ask your host if you cannot find it.

**Wix, Squarespace and similar builders:** these platforms manage most settings for you, and some cannot be changed. That is OK; focus on the other checks.

**Content-Security-Policy** is the hardest one, because a strict policy can break forms, videos or donation widgets. Leave it for last and test carefully, or ask for help.

Stuck? [Good Heart Tech offers free help to nonprofits](../../free-it-support-from-good-heart-tech.md).
