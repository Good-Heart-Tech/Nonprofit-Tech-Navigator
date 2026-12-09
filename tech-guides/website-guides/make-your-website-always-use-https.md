---
description: >-
  Send every visitor to the secure (https) version of your website, including people who type www or leave off https.
icon: shield-halved
---

# Make Your Website Always Use HTTPS

Your website should always load on the secure `https://` address. If someone types `yournonprofit.org` or `http://www.yournonprofit.org` and lands on an unsecured page, anything they type can be read or changed on the way, and browsers label the page "Not secure."

Two things should be true:

1. `http://` always redirects to `https://`.
2. Both `yournonprofit.org` and `www.yournonprofit.org` work and end up on the same secure address.

The free [Website Health Check](https://webcheck.nonprofittools.org/) tests both.

## If your domain is on Cloudflare (easiest)

1. Log in to Cloudflare and open your domain.
2. Go to **SSL/TLS > Edge Certificates** and turn on **Always Use HTTPS**.
3. Under **SSL/TLS > Overview**, set the mode to **Full (strict)**.
4. Make sure both the root record (`@`) and `www` exist under **DNS** with the orange cloud (proxied) on.

## If your domain is not on Cloudflare

* **WordPress:** In **Settings > General**, make sure both address fields start with `https://`. Many hosts also have a "Force HTTPS" switch in their control panel.
* **Wix, Squarespace and other website builders:** HTTPS is on by default. Check that both the `www` and non-`www` versions of your domain are connected in the domain settings.
* **Other hosts:** Ask your host to "redirect all HTTP traffic to HTTPS and redirect www to the main domain."

## The www version does not load

Add a DNS record for `www` that points to the same place as your main domain (usually a CNAME to your root domain or your host's address). Then set one version to redirect to the other.

Stuck? [Good Heart Tech offers free help to nonprofits](../../free-it-support-from-good-heart-tech.md).
