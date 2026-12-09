---
description: >-
  What a website security certificate is, why browsers warn visitors when it is wrong, and how to fix the most common problems.
icon: lock
---

# Fix Website SSL Certificate Problems

A security certificate (often called an SSL or TLS certificate) is what puts the padlock next to your website address. It proves your site is really yours and encrypts everything visitors send, like donation and contact forms. When it expires or is set up wrong, browsers show a full-page "Your connection is not private" warning, and most visitors leave.

You can check yours anytime with the free [Website Health Check](https://webcheck.nonprofittools.org/).

## Common problems and fixes

**The certificate expired.** Most hosts renew certificates automatically every 60 to 90 days using Let's Encrypt. If yours expired, auto-renewal stopped working.

1. Log in to your hosting control panel and find the SSL or Security section.
2. Turn on free or automatic SSL (often labeled Let's Encrypt or AutoSSL) and click renew.
3. If your domain uses Cloudflare, make sure the SSL/TLS mode is **Full (strict)** and the certificate at your host is still valid.

**The certificate is for a different address.** The certificate covers `example.org` but not `www.example.org` (or the other way around), or it belongs to your hosting company's default site. Add both versions of your domain to the certificate in your hosting panel, then reissue it.

**The certificate is self-signed or missing part of its chain.** Browsers only trust certificates from a recognized authority. Replace it with a free Let's Encrypt certificate from your host, or put the site behind Cloudflare, which provides a trusted certificate for free.

**It expires soon.** If the Health Check says your certificate expires within a few weeks, confirm auto-renew is on. If you bought a certificate by hand, set a calendar reminder 30 days before it expires.

## Prevent it next time

* Use a host that renews certificates automatically. See [WordPress Website Hosting for Nonprofits](../../tech-recommendations/it-management-and-security-solutions/wordpress-website-hosting-for-nonprofits.md).
* Put your domain on Cloudflare's free plan. See [Transfer an Existing Domain Name to Cloudflare](../domain-and-dns/transfer-an-existing-domain-name-to-cloudflare.md).

Stuck? [Good Heart Tech offers free help to nonprofits](../../free-it-support-from-good-heart-tech.md).
