---
title: "Checklist Before You Productionise an AI Website"
slug: "ai-website-production-checklist"
description: "Here is a checklist before you put an AI-built website on a real domain — SEO, security headers, forms, performance, DNS, and the boring stuff that actually breaks launches."
date: "2026-12-30"
tags: ["web", "seo", "security", "ai"]
cover: "/blog/ai-website-production-checklist.jpg"
featured: true
---

# Checklist Before You Productionise an AI Website

Here is a checklist before you connect an AI-built website to a real domain and call it live.

AI is very good at the visible part now. Design, copy, animations, sections, even the small interactions. I have seen AI-generated sites that look better than agency work.

The problem is production is mostly invisible. Google indexing, security headers, form spam, DNS records, error pages. Nobody prompts for these, so AI usually skips them. Then the preview link looks perfect and the real launch quietly breaks.

This is the exact checklist I run. Do it once on staging, then again on the real domain after launch.

---

## 1. Can Google actually find it?

This is the most common failure. The site is live, but search engines are blocked or confused.

- [ ] `/robots.txt` returns 200, allows crawling, and points to the sitemap
- [ ] `/sitemap.xml` returns 200 and lists only real, indexable pages
- [ ] No `noindex` left from staging — check meta tags **and** the `X-Robots-Tag` header
- [ ] Canonical tags point to the production domain, not the preview URL
- [ ] One clear H1 per page, unique title and meta description on every page
- [ ] Open Graph image (1200×630) so links look right on WhatsApp and LinkedIn
- [ ] Favicon and app icons actually exist, not just in the code
- [ ] Sitemap submitted in Google Search Console on launch day

On a preview link, blocking indexing is correct. On the real domain, one leftover `noindex` silently kills the whole point of the website.

Quick check from terminal:

```
curl -I https://yourdomain.com/robots.txt
curl -I https://yourdomain.com/sitemap.xml
curl -s https://yourdomain.com | grep -i noindex
```

---

## 2. DNS, domain and email

This one breaks things that were working before the website even existed.

- [ ] Export the current DNS zone before changing anything
- [ ] List every record you depend on — MX, SPF, DKIM, DMARC, verification TXT records
- [ ] Only change the records the website needs. Do not touch email records
- [ ] Lower TTL to 300 a day before cutover, raise it back after
- [ ] Decide www or non-www. The other one 301-redirects to it
- [ ] Old URLs redirect to new ones with 301/308, no redirect chains
- [ ] SSL certificate covers apex, www, and every subdomain, with auto-renewal on
- [ ] HTTP forces HTTPS with a 301, and there is zero mixed content

Most launch-day damage is boring: a lost MX record, a forgotten redirect, a form that emails nobody. This section is how you avoid all three.

---

## 3. Security headers

Most AI-generated sites ship with zero security headers. The site works, so nobody notices — until someone checks.

At minimum, production should send:

```
Content-Security-Policy: default-src 'self'; frame-ancestors 'none'
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
Cross-Origin-Opener-Policy: same-origin
```

On Netlify this is a `_headers` file. On a VPS it is a few lines in Nginx. Either way, 10 minutes of work.

Two warnings from experience:

- Test CSP in report-only mode first. A strict CSP will break your fonts, embeds and analytics if you just paste it in.
- Do not add HSTS `preload` on launch day. It is slow and painful to undo. Add it later, once every subdomain is HTTPS.

Also check the obvious leaks:

- [ ] `/.env` returns 404
- [ ] `/.git/config` returns 404
- [ ] No API keys or secrets in frontend code
- [ ] Source maps (`.js.map`) disabled in production, or consciously accepted

---

## 4. A real 404 page

Type a random URL on most AI sites and you get the host's default "Page not found". No branding, no navigation, no way back. Dead end for the user, wasted crawl for Google.

- [ ] Branded 404 with header, footer and links to real pages
- [ ] Returns a real 404 status, not a soft-404 with 200
- [ ] Check the 404 log in the first week and redirect anything real

---

## 5. The animation tax

AI loves intro animations. Logo reveal on every load. A blank screen between every click. Split-letter headings where every character animates in.

It looks premium the first time. By the fifth page, it is just waiting.

- [ ] Intros play once per session, not on every reload
- [ ] Transitions stay under ~400ms and never hide content behind them
- [ ] `prefers-reduced-motion` respected
- [ ] No horizontal overflow — test 320px to desktop, not just your monitor
- [ ] Scroll-reveal sections are readable mid-animation, not white text on pale background
- [ ] Images and icons reserve space, so nothing pops in and shifts layout

One sneaky bug: split-letter headings often extract without spaces in the DOM. Screen readers and search parsers end up reading `TRYITWITHYOURBUSINESS`. Keep a plain-text version for accessibility and hide the letter spans from assistive tech.

---

## 6. Performance, with numbers

"It feels fast" is not a check. These are Google's good thresholds:

- [ ] LCP ≤ 2.5s — largest content paints fast
- [ ] INP ≤ 200ms — clicks and taps respond fast
- [ ] CLS ≤ 0.1 — page does not jump around while loading
- [ ] Images compressed, WebP/AVIF where possible, real alt text
- [ ] Caching and compression enabled on production, not just staging
- [ ] PageSpeed run on home, a service page, and a blog post — not only the homepage

Preview scores lie. A site can score 98 performance and 66 SEO on the preview link purely because indexing is blocked there. Re-run everything on the real domain.

---

## 7. Forms are where it gets real

A contact form that looks good is not the same as a form that works safely.

- [ ] Empty submit shows clear errors and focuses the first broken field
- [ ] Validation also happens on the server, not only in the browser
- [ ] Spam protection — honeypot, rate limiting, or captcha
- [ ] Test submission actually arrives, including at Gmail and Outlook addresses
- [ ] No personal data leaking into URLs
- [ ] Privacy page says what happens to the data, with a last-updated date
- [ ] Terms page date actually shown, cookie/analytics disclosure if you track

If the form collects name, phone and business details, that last part is not decoration.

---

## 8. Schema and proof

AI usually adds structured data, but often duplicates it — two Organization blocks, a LocalBusiness with half the fields missing, FAQ schema on pages where the FAQs are not visible.

- [ ] One clean schema graph, no duplicate entities
- [ ] Article schema with date and author on blog posts
- [ ] Service schema on service pages
- [ ] Breadcrumbs in schema = breadcrumbs visible on the page
- [ ] Validated in Google's Rich Results Test

The other half is trust. Claims need something behind them — client logos, testimonials, case studies, pricing ranges, a real address. Design gets people to stay. Proof gets them to enquire.

---

## 9. Analytics, monitoring, backups

Launch day is not the finish line. It is when real users start finding the bugs you missed.

- [ ] Analytics connected and verified with a real visit, not just the snippet pasted
- [ ] Search Console property verified for the exact domain you serve
- [ ] Uptime monitoring on, alerting a human
- [ ] Error logging on, and someone actually reads it
- [ ] Backup taken before launch, and a restore tested once
- [ ] First week: check 404 logs, Search Console coverage, and form submissions daily

---

## 10. The final manual pass

Automated tools will not catch the transition that hangs, the menu that traps focus, or the button that does nothing on mobile.

Click every page yourself. Submit every form. Open every external link. Do it on a real phone, on mobile data, not only your laptop on office wifi.

That one pass catches more real problems than any score.

---

## The point

I am not against AI-built websites. I use AI in my own workflow every day, and the design quality it produces now is genuinely good.

But AI optimises for what you can see. Production is mostly about what you cannot — indexing, headers, DNS, error pages, form safety.

**The design is the afternoon's work. This checklist is the difference between a preview link and a product.**
