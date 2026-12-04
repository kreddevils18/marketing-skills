# sameAs profile catalog

The set of profiles a product is expected to have, in the order to create them. Use it
to build the project's `sameas-profiles.json` (format at the end), then create every
missing profile in the chosen set (SKILL.md section 3) before judging and shipping.

Signup URLs and platform rules drift: open the URL and follow what the page shows now.

## Pick the set

| Product type | Core set (create all) | Add when the product has it |
|---|---|---|
| Consumer app (B2C, iOS/Android) | X, Instagram, Threads, TikTok, YouTube, Pinterest, Bluesky | App Store, Google Play, AlternativeTo, Facebook Page |
| B2B SaaS, developer or AI tool | X, LinkedIn company page, Bluesky, YouTube | GitHub organization, Crunchbase, F6S, G2, Capterra, StackShare, SaaSHub, AlternativeTo |
| Company with several products | Company: X, LinkedIn company page, GitHub organization | Each product: its own socials only if it posts separately; its store pages always |

A profile in the core set that is missing is work to do, not a final verdict. A profile
outside the core set is created only when the user asks for it.

## Tier 1: brand socials (created by account signup)

| Platform | Signup | Needs first | Link back to the site | Notes |
|---|---|---|---|---|
| X | `https://x.com/i/flow/signup` | Email, phone may be asked | Profile "Website" field | Use the brand handle, not the founder's account |
| Instagram | `https://www.instagram.com/accounts/emailsignup/` | Email | Bio link after switching to a Professional account | Threads is created from this account |
| Threads | `https://www.threads.net/` (log in with the Instagram account) | The Instagram account | Profile link field | Same handle as Instagram |
| TikTok | `https://www.tiktok.com/signup` | Email or phone | Website field needs a Business account | Switch to Business in settings to unlock the link |
| YouTube | `https://www.youtube.com/account` then "Create a channel" with a custom name | A Google account | Channel "Links" section | Create a brand channel, not the personal one |
| Pinterest | `https://www.pinterest.com/business/create/` | Email | Claim the website (meta tag or DNS) | The claimed site is a strong link back |
| Bluesky | `https://bsky.app/` | Email | Set the handle to the domain (DNS TXT `_atproto`) | A domain handle proves ownership by itself |
| Facebook Page | `https://www.facebook.com/pages/create` | A personal Facebook account | Page "Website" field | The Page, never the personal profile, goes in sameAs |
| LinkedIn company page | `https://www.linkedin.com/company/setup/new/` | A personal LinkedIn account | Page "Website" field | |

## Tier 2: company and developer profiles

| Platform | Create | Notes |
|---|---|---|
| GitHub organization | `https://github.com/account/organizations/new` | Verify the domain in org settings |
| Crunchbase | `https://www.crunchbase.com/add-new` | Goes through review; status `pending` until approved |
| F6S | `https://www.f6s.com/` (create a company profile) | |

## Tier 3: listings (created by a release or a submission)

| Page | Created by | Entity level |
|---|---|---|
| App Store, Google Play | The app's store release, not a signup | App node |
| AlternativeTo, SaaSHub, StackShare, G2, Capterra, GetApp, Software Advice | `directory-submissions` | App or product node (Organization for a single-product brand) |

Record these in `sameas-profiles.json` too, with status `pending` while in review, so the
next run rechecks them instead of forgetting them.

## Brand kit (fill every profile the same way)

Take each value from the site before asking the user:

- **Handle:** one handle for every platform, checked for availability on each before the
  first signup. If it is taken somewhere, ask the user for one fallback and use it everywhere.
- **Display name:** the brand name exactly as in the site's JSON-LD `name`.
- **Bio:** the site's meta description cut to the platform limit (Instagram and TikTok
  80 to 150 characters). No emojis or hype words.
- **Link:** the site's canonical URL.
- **Avatar:** the site's square logo (512x512 or larger).
- **Contact email:** a brand role address (`hello@` or `support@` on the domain), never a
  personal address or phone number.

## `sameas-profiles.json`

Keep it beside the project's marketing or SEO files (or the web app root when there are
none). Check it before every run and update it after every step.

```json
{
  "entity": { "name": "Doodle Moments", "type": "consumer-app", "site": "https://doodlemoments.co" },
  "handle": "doodlemoments",
  "profiles": [
    {
      "platform": "Instagram",
      "tier": 1,
      "node": "Organization",
      "status": "missing",
      "url": null,
      "checkedAt": "2026-12-04",
      "next": "Create the account; switch to Professional; add the site link"
    }
  ]
}
```

`status` is one of `missing` (not created), `creating` (signup started, waiting on the
user for a code or approval), `pending` (created but in review or not public yet),
`live` (passes every check in SKILL.md section 4, goes into code) and `skipped` (the
user declined it, with the reason in `next`).
