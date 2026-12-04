# organization-sameas

Gives a site's entity a defined set of official profiles and keeps its schema.org `sameAs` limited to the ones that belong to it: missing brand profiles are created with you in your browser, each candidate page gets a yes or no with the reason, the change ships through your release flow, and you get proof that it is live.

## Install

```sh
npx skills add https://github.com/kreddevils18/skills --skill organization-sameas
```

Or paste this prompt into any agent. It loads the skill for the task without installing it:

```text
Run `npx skills use "https://github.com/kreddevils18/skills" --skill "organization-sameas"` and follow the generated skill instructions now. Read its complete output, redirecting it to a temporary file first if necessary. Resolve relative paths from the supporting-files directory it provides.
```

Manual install for Claude Code:

```sh
git clone https://github.com/kreddevils18/skills
cp -R skills/skills/organization-sameas ~/.claude/skills/
```

## Use

The skill loads when you ask which pages belong in `sameAs`, to add profiles or listings to it, or to show that it is live. You can also call it by name: `/organization-sameas` in Claude Code, `$organization-sameas` in Codex.

| You say | What the agent does |
| --- | --- |
| "Should any of these pages go into sameAs?" | Identifies which entity each page is about, opens each URL and gives a verdict with one line of reason |
| "Add G2 and Capterra to sameAs and release" | Edits the single source list, runs the JSON-LD test, follows your release flow and counts the links on production |
| "Add sameAs for entity identity" (brand has few profiles) | Builds `sameas-profiles.json` from the core set for the product type, asks once which missing profiles to create, drives each signup in your Chrome while you type passwords and codes, fills the profile and checks it from outside |
| "Show me that sameAs is live" | Captures a real Schema Markup Validator screenshot of the live URL |

## What it covers

- Single-product brands versus companies with several products, and founder accounts on a `founder` node.
- A core profile set per product type (consumer app, B2B SaaS, multi-product company) with signup URLs, who owns each account (the founder's personal login, reused by later products) and link-back rules. Product facts come from `directory-submissions`' `submission-manifest.json` plus a `sameas` block; covers and avatar are made before any signup; every step is logged in `sameas-profiles.json`.
- Form safety: no hidden or honeypot fields, embedded forms in their own tab, verification codes asked right away, and no payment (X Premium, Meta Verified) without your approval.
- Inclusion and exclusion rules, with candidate pages per platform type.
- Release and verification steps, written around the author's product (meettako) as the worked example.

Not covered: submitting to directories and review sites, a full SEO audit, moving domains.

## Security audit

Passed 7 of 7 checks on 2026-12-04 (`ak:skill-creator` audit): no scripts or secrets. It checks live pages, runs a read-only `curl` of your site and can ship code when you ask; production deploys need your go-ahead. Creating accounts needs your yes per batch, and you type every password and verification code. See [`audits/organization-sameas.json`](../../audits/organization-sameas.json).
