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

## Who owns the account: login versus public contact

Two different emails are involved, and only one of them is ever public:

- **Login (account owner):** the founder's personal account or email, so one person
  keeps access to every product's pages from one place and can add the next product
  later without a new mailbox. It is never shown on the profile and never written into
  the repository.
- **Public contact:** the brand's role address (`hello@` or `support@` on the domain),
  in any contact or email field the profile shows. Personal phone numbers and home
  addresses never go in a public field.

Each platform falls into one of two account models (confirm on the signup page; the
rules change):

- **Shared:** one personal login owns many brand pages. Sign in as the founder and create
  the brand page under that account. Every later product reuses the same login.
- **Per brand:** each account needs its own email. Use a plus alias of the founder's
  personal email (`name+<handle>@…`) when the mail provider supports it, so mail still
  lands in the personal inbox; otherwise use the brand role address. Record which one in
  `sameas-profiles.json` without writing the address itself.

## Tier 1: brand socials (created by account signup)

| Platform | Signup | Account model | Link back to the site | Notes |
|---|---|---|---|---|
| X | `https://x.com/i/flow/signup` | Per brand (plus alias); switch between accounts in the app | Profile "Website" field | Use the brand handle, not the founder's account |
| Instagram | Logged in as the founder: Accounts Center, "Add account", "Create new account" | Shared through Accounts Center | Bio link after switching to a Professional account | Threads is created from this account |
| Threads | `https://www.threads.net/` (log in with the brand's Instagram) | Follows Instagram | Profile link field | Same handle as Instagram |
| TikTok | `https://www.tiktok.com/signup` | Per brand (plus alias); TikTok Business Center can manage several later | Website field needs a Business account | Switch to Business in settings to unlock the link |
| YouTube | Logged in as the founder: `https://www.youtube.com/account`, "Create a channel" with a custom name | Shared: one Google account holds many brand channels | Channel "Links" section | Create a brand channel, not the personal one |
| Pinterest | Logged in as the founder: "Add account", create a linked business account | Shared, up to the platform's linked-account limit | Claim the website (meta tag or DNS) | The claimed site is a strong link back |
| Bluesky | `https://bsky.app/` | Per brand (personal email if the signup accepts it, else plus alias) | Set the handle to the domain (DNS TXT `_atproto`) | A domain handle proves ownership by itself |
| Facebook Page | `https://www.facebook.com/pages/create` | Shared: the founder's profile admins every Page | Page "Website" field | The Page, never the personal profile, goes in sameAs |
| LinkedIn company page | `https://www.linkedin.com/company/setup/new/` | Shared: the founder's profile admins every page | Page "Website" field | |

## Tier 2: company and developer profiles

| Platform | Create | Account model | Notes |
|---|---|---|---|
| GitHub organization | `https://github.com/account/organizations/new` | Shared: the founder's account owns every org | Verify the domain in org settings |
| Crunchbase | `https://www.crunchbase.com/add-new` | Shared: the founder's user account edits several profiles | Goes through review; status `pending` until approved |
| F6S | `https://www.f6s.com/` (create a company profile) | Shared | |

## Tier 3: listings (created by a release or a submission)

| Page | Created by | Entity level |
|---|---|---|
| App Store, Google Play | The app's store release, not a signup | App node |
| AlternativeTo, SaaSHub, StackShare, G2, Capterra, GetApp, Software Advice | `directory-submissions`, from the founder's one vendor or user account per site, which lists every later product too | App or product node (Organization for a single-product brand) |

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
- **Login:** the founder's personal account, or a plus alias of their email on per-brand
  platforms (see "Who owns the account").
- **Public contact email:** the brand role address (`hello@` or `support@` on the
  domain), never the personal address or a phone number.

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
      "login": "founder account (shared)",
      "url": null,
      "checkedAt": "2026-12-04",
      "next": "Create the account; switch to Professional; add the site link"
    }
  ]
}
```

`login` says which account owns the profile (`founder account (shared)`, `plus alias
+<handle>` or `brand role address`), never the address itself. `status` is one of `missing` (not created), `creating` (signup started, waiting on the
user for a code or approval), `pending` (created but in review or not public yet),
`live` (passes every check in SKILL.md section 4, goes into code) and `skipped` (the
user declined it, with the reason in `next`).
