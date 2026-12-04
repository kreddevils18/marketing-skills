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

A profile in the core set that is missing is work to do, not a final verdict. The right
column is optional: record a row there only when the page already exists or the user
asks for it, and offer the optional ones once in the approval message.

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

## Product facts: reuse `submission-manifest.json`

Profiles and directory listings ask for the same facts, so both skills read one file.
Open the project's `submission-manifest.json` (format in `directory-submissions`, step 1).
If it does not exist, create it in that exact format from the codebase and the site,
asking the user only for missing facts. Then add one `sameas` block for what only
profiles need; do not copy name, taglines, descriptions, logo or contact page into it.

```json
{
  "sameas": {
    "handle": "doodlemoments",
    "handle_fallback": null,
    "bio_80c": "Short bio for Instagram and TikTok (<=80c)",
    "bio_150c": "Bio for X, Threads, Bluesky, Pinterest (<=150c)",
    "public_contact_email": "hello@doodlemoments.co",
    "avatar_1024": "https://doodlemoments.co/brand/avatar-1024.png",
    "cover_x_1500x500": "https://doodlemoments.co/brand/cover-x-1500x500.png",
    "cover_youtube_2560x1440": "https://doodlemoments.co/brand/cover-youtube-2560x1440.png",
    "cover_linkedin_1128x191": "https://doodlemoments.co/brand/cover-linkedin-1128x191.png",
    "cover_facebook_1640x624": "https://doodlemoments.co/brand/cover-facebook-1640x624.png"
  }
}
```

- **Handle:** one handle everywhere, checked for availability on every platform before
  the first signup. If it is taken somewhere, ask the user for one fallback and use it
  everywhere.
- **Display name:** `product.name`, exactly as the site's JSON-LD `name`.
- **Bio:** from `copy.description_160c`, cut to each limit. No emojis or hype words.
- **Link:** `product.url`.
- **Login:** the founder's personal account, or a plus alias of their email on per-brand
  platforms (see "Who owns the account"). Never stored in the manifest.
- **Public contact email:** the brand role address, never the personal address or a phone number.

## Assets: ready before the first signup

Do not start a signup until every image the chosen set needs exists. A profile with a
default avatar or an empty header looks abandoned, and coming back to fill it later is
the step that gets skipped. Confirm the current sizes on each platform's help page.

| Asset | Size | Used by |
|---|---|---|
| Square avatar (logo on a solid background, safe inside a circle crop) | 1024x1024 PNG | Every platform |
| X header | 1500x500 | X |
| YouTube banner (text inside the 1546x423 center safe area) | 2560x1440 | YouTube |
| LinkedIn cover | 1128x191 | LinkedIn company page |
| Facebook cover | 1640x624 | Facebook Page |
| Bluesky banner | 3000x1000 | Bluesky |
| Screenshots, OG image | as in `submission-manifest.json` | Pinterest first pins, YouTube channel trailer thumbnail, listings |

Build covers from the site's own visuals (hero, screenshots, brand colors) and commit
them under the site's public brand folder so the manifest URLs resolve.

## `sameas-profiles.json`

Keep it in a folder git ignores (`plans/marketing/` when `plans/` is ignored), next to
`submission-manifest.json`: the site never reads either file, and the attempt log would
otherwise add commit noise to product PRs and publish how the accounts were set up.
Check it before every run and update it after every step.

```json
{
  "entity": { "name": "Doodle Moments", "type": "consumer-app", "site": "https://doodlemoments.co" },
  "handle": "doodlemoments",
  "profiles": [
    {
      "platform": "Instagram",
      "tier": 1,
      "node": "Organization",
      "status": "creating",
      "login": "founder account (shared)",
      "url": null,
      "checkedAt": "2026-12-04",
      "next": "User enters the email code, then switch to Professional and add the site link",
      "attempts": [
        {
          "at": "2026-12-04T11:02:00+07:00",
          "step": "signup",
          "result": "waiting_on_user",
          "url": "https://www.instagram.com/accounts/emailsignup/",
          "media": [],
          "notes": "Handle doodlemoments available; account created, email code sent"
        }
      ]
    }
  ]
}
```

`login` says which account owns the profile (`founder account (shared)`, `plus alias
+<handle>` or `brand role address`), never the address itself. `status` is one of `unknown` (handle not checked conclusively yet), `missing` (not created), `creating` (signup started, waiting on the
user for a code or approval), `pending` (created but in review or not public yet),
`live` (passes every check in SKILL.md section 4, goes into code), `skipped` (the
user declined it, with the reason in `next`) and `skipped_paid` (the next step needs a
payment the user has not approved).

`attempts` is append-only: one receipt per step tried (`signup`, `verify_email`,
`fill_profile`, `business_mode`, `check_public`), with the time, result
(`done`, `waiting_on_user`, `failed`, `skipped_paid`), the page URL, the images attached
in `media` and a one-line note. A rerun reads it first, skips every step already `done`
and resumes at the first one that is not.
