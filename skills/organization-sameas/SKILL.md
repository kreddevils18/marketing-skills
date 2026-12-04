---
name: organization-sameas
description: "Decide which official profiles belong in a site's schema.org sameAs, create the missing brand profiles from a defined set with browser or computer use, update the list in code, ship it through the project's release flow and prove it live on production with a real Schema Markup Validator screenshot. Use when asked which pages to add to sameAs, to add new profiles or listings to sameAs, to set up the brand profiles sameAs needs, or to show that sameAs is live. Not for submitting to directories (directory-submissions) or a full SEO audit."
when_to_use: "The user asks whether a page should go into sameAs, asks to add profiles or listings to Organization or app schema sameAs, asks to create the brand's social profiles for entity identity, or wants proof that sameAs is live."
metadata:
  version: 1.2.0
---

# Organization sameAs

Gives a site's entity a full, defined set of official profiles, keeps `sameAs` limited to
the ones Google can safely join into one entity, and gets each change onto production
with evidence. A profile the set expects but the brand does not have yet is created, not
reported as missing. The reader is the founder: they want a short yes or no per page
with the reason, the profiles created for them, then a live link count and a screenshot
they can post.

## When to use

- "Có trang nào cần đưa vào sameAs không?", "add G2 and Capterra to sameAs", "add and release".
- "Add sameAs for entity identity" on a site whose brand has few or no profiles yet.
- A listing or profile just went live and the user wants it linked to the entity.
- The user needs a screenshot proving sameAs is on the website.
- Not for: submitting listings to directories and review sites (`directory-submissions`), JSON-LD for
  other schema types or a full SEO audit (`seo-audit`), moving domains (`domain-migration`).

## 1. Identify the entity first

Before judging any page, decide which entity each `sameAs` belongs to, because a wrong
merge tells Google that different things are one.

- **Single-product brand** (company name = product name, e.g. meettako): one
  `Organization.sameAs` holds the brand socials and the product's listings and review
  pages. If the graph already has a separate app or product node, store pages (App
  Store, Google Play) go in that node's `sameAs` instead.
- **Company with several products** (one developer publishing several apps):
  `Organization.sameAs` holds only the company's own profiles. Each product's App Store
  page, product socials and listings go in that product's own node (`MobileApplication`
  or `SoftwareApplication`) with its own `sameAs`, linked to the company by `publisher`.
- B2B or B2C does not change the inclusion rules below; it only changes which candidate
  pages exist (see the reference).

Read the site's JSON-LD source and the current list before proposing changes. If the
code does not show which entity a page is about, ask the user.

A founder's or employee's personal account (their own X, LinkedIn or GitHub) is about a
person: put it on a `founder` `Person` node with its own `sameAs`, never in the
brand's `Organization.sameAs`.

## 2. Build the profile set

Open `references/sameas-profiles.md`, pick the core set for the product type, and write
or update `sameas-profiles.json` in the project with one entry per profile (read its
`attempts` first, so a rerun skips steps already done). Both state files are working
notes, not code: keep them in a folder git ignores (`plans/marketing/` when `plans/` is
ignored; otherwise ask) and never commit them. If `submission-manifest.json` already
sits in the project root from `directory-submissions`, read it there. Each entry starts from: live pages
found in code, on the site's footer and by searching the brand handle, and `missing`
for the rest. Check handles in the browser while logged out: `curl` gets a login wall
from Instagram, TikTok, Threads and X, so its answer there proves nothing. Mark a handle
`unknown` rather than guess, and settle it on the signup page. Recheck every `pending` and `creating` entry from the last run.

Show the user the set as a table (platform, status, URL or next step) before creating
anything.

## 3. Create the missing profiles

A `missing` profile in the core set is created in this run, not left as "not yet".

1. **Prepare facts and images first.** Read the project's `submission-manifest.json`
   (the `directory-submissions` format), create it if it is missing, and add its
   `sameas` block (handle, short bios, public contact email, avatar and covers). Make
   every image the chosen set needs before any signup; the sizes are in the reference.
2. **Ask once for the batch.** Creating accounts needs the user's explicit yes: list the
   platforms, the handle, the login each one uses, the bio and the images, and create
   only the ones they approve. Ask in the same message for the email that plus aliases
   build on; use it only in the signup forms and never write it into a file. Brand
   images and a Bluesky domain-handle DNS record are changes to the project: list them
   in the same approval and ship them through the project's release flow (section 5). A declined one becomes
   `skipped` with their reason.
3. **Drive the signup.** Web signups run in the user's real browser through Claude in
   Chrome (computer use only reads browser windows); a platform that signs up only in a
   desktop app runs through computer use. Check handle availability on every platform
   before the first signup. Own every profile from the founder's personal login, so the
   next product reuses it: on shared platforms create the brand page under the founder's
   account; on per-brand platforms sign up with a plus alias of the founder's email. The
   personal email is a login only; public contact fields get the brand role address.
4. **Leave secrets to the user.** The user types every password, verification code,
   phone number and CAPTCHA, or approves it in their password manager. Set the status to
   `creating`, tell them what the page is waiting for, and continue when they say it is
   done. Never type a password, and never accept terms or cookie banners beyond the
   minimum without asking. Ask for the email or SMS code as soon as it is sent, so the
   account does not sit unverified.
5. **Fill the profile** from the manifest: display name, bio, website link, avatar,
   cover, and the platform's business or professional mode when the link needs it.
6. **Check it from outside**: open the profile URL logged out (or `curl` it) and confirm
   it is public, under the brand name and shows the site link. Then set it `live`, or
   `pending` with the reason (in review, link unlocks later) and the date to recheck.

Form rules for every signup and profile page:

- Never fill a hidden field (`type="hidden"`, `display:none`, `aria-hidden="true"`,
  `tabindex="-1"`) or one named or labelled as a trap (`_honeypot`, `bot-field`, "Leave
  this empty").
- If a form is embedded (Typeform, Tally, Fillout, an iframe), open its own URL in a new
  top-level tab so inputs and uploads work.
- Upload images yourself, not through the user. When a page has no file input and its
  "Upload" button opens the system picker (Bluesky), first patch the page so the
  picker's `<input type="file">` is kept instead of clicked
  (`HTMLInputElement.prototype.click` and `EventTarget.prototype.dispatchEvent`),
  press the button, then upload to that input.
- Check images on the public profile, not the editor preview: a platform's default
  avatar (Bluesky's "@" circle) is not the brand avatar.
- Spend nothing. Paid verification or upgrades (X Premium, Meta Verified, LinkedIn
  Premium Page) are never needed for `sameAs`: decline them. If a step cannot continue
  without paying, record `skipped_paid` and move to the next platform; pay only when
  the user approves that exact purchase.
- After every step, append a receipt to that profile's `attempts` in
  `sameas-profiles.json`: time, step, result, URL, images attached and a one-line note.

Listings on review sites and directories are submitted by `directory-submissions`;
track them here as `pending` until they pass section 4.

## 4. Judge each candidate page

A page goes in only when all hold, checked by opening the live URL now:

- it is live (no 404, no "pending review", not behind a login), and stable; use the
  canonical URL the page resolves to, so a renamed store slug is corrected in code;
- it is about this entity only, under the same name, and links back to the site;
- the account behind it belongs to the user (signed up and verified).

Always exclude: launch-day pages (Product Hunt launch posts, TinyLaunch, PeerPush and
similar), pages that list many products, a project inside someone's personal profile
(e.g. Peerlist), listings still in review, and platforms where signup has not finished
(e.g. Trustpilot before the business page exists). Give the user each verdict with one
line of reason; detailed candidate lists are in `references/candidate-pages.md`.

## 5. Ship the change

Edit the single source list in code (meettako: `apps/web/src/lib/official-profiles.ts`)
and run the project's JSON-LD test. Then follow the project's own release flow; for
meettako that is story PR to `develop`, release PR `develop` to `master`, deploy `master`
via `/ak-deploy` or the Dokploy helper.

- Merge a PR only after its CI checks finish green, in a separate step from opening it.
  Merging while checks were pending happened once; never repeat it.
- Do not create a git tag or GitHub Release unless the user announced a version.
- Deploying to production needs the user's go-ahead ("merge and deploy", "add and release").

## 6. Verify and prove

```bash
curl -s https://<domain> | grep -o '"sameAs":\[[^]]*\]'
```

Count the links and compare with the list you shipped. For a post or Notion page, capture
a real screenshot of https://validator.schema.org/ run on the live URL. Never build a
mock or re-styled image and present it as a screenshot: it was rejected once as fake.
The validator nests `Organization` under the product's `publisher` when the graph uses
an `@id` reference; that is expected, not an error.

## Done when

- Every profile in the core set is `live` and in the shipped list, or has a status with
  a concrete next step and date (`creating` waiting on the user, `pending` in review,
  `skipped` with the user's reason). "Not created yet" alone is not a result.
- `sameas-profiles.json` matches what was found and created.
- Every candidate has a verdict with its reason, and excluded pages say what would make
  them eligible (e.g. "after SaaSHub approval").
- Production HTML contains exactly the intended links, shown by the `curl` output.
- If proof was requested, the screenshot is a real capture of the live result.
- If CI, deploy or the validator could not run, say so; that is not a pass.

## Resources

- `references/sameas-profiles.md`: open at section 2. The core profile set per product
  type, signup URLs, who owns each account, how it links back, the `sameas` block for
  `submission-manifest.json`, image sizes and the `sameas-profiles.json` format with its
  attempt log.
- `references/candidate-pages.md`: open when listing which pages a product could add,
  per platform type, with the B2B and B2C candidate sets and the common exclusions.
