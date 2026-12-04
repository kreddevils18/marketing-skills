---
name: organization-sameas
description: "Decide which official profiles belong in a site's schema.org sameAs, update the list in code, ship it through the project's release flow and prove it live on production with a real Schema Markup Validator screenshot. Use when asked which pages to add to sameAs, to add new profiles or listings to sameAs, or to show that sameAs is live. Not for submitting to directories (directory-submissions) or a full SEO audit."
when_to_use: "The user asks whether a page should go into sameAs, asks to add profiles or listings to Organization or app schema sameAs, or wants proof that sameAs is live."
---

# Organization sameAs

Keeps a site's `sameAs` limited to profiles that Google can safely join into one entity,
and gets each change onto production with evidence. The reader is the founder: they
want a short yes or no per candidate page with the reason, then a live link count and a
screenshot they can post.

## When to use

- "Có trang nào cần đưa vào sameAs không?", "add G2 and Capterra to sameAs", "add and release".
- A listing or profile just went live and the user wants it linked to the entity.
- The user needs a screenshot proving sameAs is on the website.
- Not for: creating accounts or submitting listings (`directory-submissions`), JSON-LD for
  other schema types or a full SEO audit (`seo-audit`), moving domains (`domain-migration`).

## 1. Identify the entity first

Before judging any page, decide which entity each `sameAs` belongs to, because a wrong
merge tells Google that different things are one.

- **Single-product brand** (company name = product name, e.g. meettako): one
  `Organization.sameAs` holds the brand socials and the product's listings and review pages.
- **Company with several products** (one developer publishing several apps):
  `Organization.sameAs` holds only the company's own profiles. Each product's App Store
  page, product socials and listings go in that product's own node (`MobileApplication`
  or `SoftwareApplication`) with its own `sameAs`, linked to the company by `publisher`.
- B2B or B2C does not change the inclusion rules below; it only changes which candidate
  pages exist (see the reference).

Read the site's JSON-LD source and the current list before proposing changes. If the
code does not show which entity a page is about, ask the user.

## 2. Judge each candidate page

A page goes in only when all hold, checked by opening the live URL now:

- it is live (no 404, no "pending review", not behind a login), and stable;
- it is about this entity only, under the same name, and links back to the site;
- the account behind it belongs to the user (signed up and verified).

Always exclude: launch-day pages (Product Hunt launch posts, TinyLaunch, PeerPush and
similar), pages that list many products, a project inside someone's personal profile
(e.g. Peerlist), listings still in review, and platforms where signup has not finished
(e.g. Trustpilot before the business page exists). Give the user each verdict with one
line of reason; detailed candidate lists are in `references/candidate-pages.md`.

## 3. Ship the change

Edit the single source list in code (meettako: `apps/web/src/lib/official-profiles.ts`)
and run the project's JSON-LD test. Then follow the project's own release flow; for
meettako that is story PR to `develop`, release PR `develop` to `master`, deploy `master`
via `/ak-deploy` or the Dokploy helper.

- Merge a PR only after its CI checks finish green, in a separate step from opening it.
  Merging while checks were pending happened once; never repeat it.
- Do not create a git tag or GitHub Release unless the user announced a version.
- Deploying to production needs the user's go-ahead ("merge and deploy", "add and release").

## 4. Verify and prove

```bash
curl -s https://<domain> | grep -o '"sameAs":\[[^]]*\]'
```

Count the links and compare with the list you shipped. For a post or Notion page, capture
a real screenshot of https://validator.schema.org/ run on the live URL. Never build a
mock or re-styled image and present it as a screenshot: it was rejected once as fake.
The validator nests `Organization` under the product's `publisher` when the graph uses
an `@id` reference; that is expected, not an error.

## Done when

- Every candidate has a verdict with its reason, and excluded pages say what would make
  them eligible (e.g. "after SaaSHub approval").
- Production HTML contains exactly the intended links, shown by the `curl` output.
- If proof was requested, the screenshot is a real capture of the live result.
- If CI, deploy or the validator could not run, say so; that is not a pass.

## Resources

- `references/candidate-pages.md`: open when listing which pages a product could add,
  per platform type, with the B2B and B2C candidate sets and the common exclusions.
