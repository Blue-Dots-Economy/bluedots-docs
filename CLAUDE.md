# CLAUDE.md

## Architecture

This is an [Astro](https://astro.build) + [Starlight](https://starlight.astro.build) documentation site, deployed to GitHub Pages via `.github/workflows/deploy.yml` (uses `withastro/action`), served at the custom domain `docs.bluedotseconomy.org`.

**Key files:**

- `astro.config.mjs` — single source of truth for the sidebar navigation (information architecture). Every page must have a matching `slug` entry here before it becomes reachable from the nav.
- `src/content.config.ts` — registers the `docs` collection using Starlight's loader/schema; no custom fields added yet.
- `src/styles/custom.css` — theme accent overrides plus the dot palette (`--dot-<colour>` for light and dark, `.dot-name--<colour>`). `DotCard.astro` holds the per-colour card rules; a new colour needs both files and a `public/dots/dot-<colour>.svg`.
- `src/content/docs/` — all documentation as `.md` or `.mdx` with Starlight frontmatter (`title`, `description`, `sidebar.order`).

**Deployment config (`astro.config.mjs`):**

```js
site: 'https://docs.bluedotseconomy.org',
```

No `base` — the site is served from the domain root, so internal links are root-relative (`/deploy/...`, not `/bluedots-docs/deploy/...`). `public/CNAME` pins the custom domain across Pages deploys.

## Domains

- **Canonical host:** `docs.bluedotseconomy.org` — set in both `public/CNAME` and `site` (above). Keep the two in sync; `site` drives canonical tags and the sitemap.
- **`public/CNAME` does not change the domain here.** Pages on this repo uses the *GitHub Actions* source (`build_type: workflow`), and that source ignores the `CNAME` file in the artifact — the custom domain lives only in Settings → Pages (`gh api -X PUT repos/:owner/:repo/pages -f cname=…`). The committed file is documentation plus insurance if the repo is ever switched to a branch source. Changing a domain means changing **both**.
- **Legacy host:** `docs-signals-dpg.bluedotseconomy.org` redirects here. It is served by a separate redirect-only Pages repo, because GitHub Pages allows one custom domain per repository. Do **not** re-add the legacy host to this repo's `CNAME` — that would break the redirect and steal the domain claim.
- DNS for both hosts lives at GoDaddy (`ns55/ns56.domaincontrol.com`), each a CNAME to `blue-dots-economy.github.io`.
- Full switchover procedure and rollback: `docs/superpowers/plans/2026-07-30-dual-domain-docs-redirect.md`.

## Adding / editing content

- Drop `.md` or `.mdx` files under `src/content/docs/<section>/`.
- Add a matching `{ label, slug }` entry to the sidebar array in `astro.config.mjs`.
- MDX pages can import Starlight components: `Card`, `CardGrid`, `LinkCard`, `Tabs`, etc.
- The landing page (`src/content/docs/index.mdx`) uses `template: splash` — it is MDX, not plain Markdown.

### Local preview

```bash
pnpm install
pnpm dev        # local dev server (under /)
pnpm build      # production build to dist/
pnpm preview    # preview the production build
```

Docker alternative (local dev only — Pages deploy is unaffected): `docker compose up --build` for the dev server on `127.0.0.1:4321`; `docker compose run --rm --build validate` for build + `check:links`. `pnpm check` (astro check) is not in `validate` yet — it has pre-existing type errors in `astro.config.mjs` and `src/components/ApiPageTitle.astro`.

## Information architecture

The sidebar in `astro.config.mjs` is the authoritative list of sections and slugs. Since the v1 restructure it has three persona-led sections, each with an `index.md` that names who it is for:

| Section | Folder | For |
|---|---|---|
| Knowing about Blue Dots | `about/` | Implementation in-charge, network operator, PMU, SI, voice AI provider |
| Getting Started | `get-started/` | All of the above, plus the cloud or hosting provider |
| Start your Deployment | `deploy/` (+ `api/`) | SI, voice AI provider, cloud or hosting provider |
| Run a Programme | `operate/` | Adopting department or district team, operations lead and call reviewers, aggregators: activating a district and running the voice agents day to day |
| Security | `security/` | Evaluators, procurement, implementation in-charge; see "Security status" below |
| Releases | `src/releases/` (pages in `src/pages/releases/`) | Anyone deploying or upgrading; see "Releases" below |

- **Planned pages** exist as a stub with a `:::note[Coming soon]` aside and a `Soon` sidebar badge. Remove both when the page gets content.
- **Moved pages keep their old URL** through `redirects` in `astro.config.mjs`. When you move a page, add a redirect.
- **Pages kept out of the sidebar:** `explore/*` and `overview/paradox-of-proximity` (moving to bluedotseconomy.org), `guides/cicd-and-builds` and `community/contributing` (moving to the repos), `community/roadmap` (placement not decided). They are still built so existing links work. Do not link to them from new pages.

## Releases

`/releases/` lists every sprint, newest first; `/releases/<sprint>/` has one entry per tag, newest first. Both are Astro pages (`src/pages/releases/`) built from the `releases` collection, so there is no sidebar slug and `starlight-links-validator` skips `/releases/` links. The old `community/release-notes` page redirects here.

| Kind | Tag | Cut from | Entry folder | Label |
|---|---|---|---|---|
| Candidate (tested in UAT) | `202611-s1-rc2` | `develop` | `rc2` | Candidate |
| Release (after sign-off) | `202611-s1` | `main` | `release` | Released |
| Hotfix | `202611-s1.1` | `release/202611-s1` | `hotfix1` | Hotfix |

Within a sprint, candidates come first, then the release, then hotfixes (`rc1 < rc10 < release < .1 < .2`). The index shows "Released as" once a sprint has a release, otherwise its newest candidate. Ordering lives in `src/lib/releases.mjs`; the collection glob and `src/lib/remark-release-headings.mjs` accept the same folder names.

```
src/releases/<sprint>/<entry>/notes.md               # release-wide notes, human-owned
src/releases/<sprint>/<entry>/components/<repo>.md   # one per repo that cut the tag, CI-owned
```

- **Ownership:** the `create-release` workflow in each service repo writes only `components/<repo>.md`, on a `release-notes/<tag>` branch and PR. Candidate tags (`-rcN`) open it into `develop`, so the entry is checked on the dev site during UAT; release and hotfix tags open it into `main`, the live site. Candidate entries reach the live site with the next `develop` → `main` promotion. It never touches `notes.md`. People write `notes.md`, drafted by the `release-page` skill and edited by hand. Sections and tone: `docs/release-notes-style.md`.
- **Merging the `release-notes/<tag>` PR publishes the entry.** An entry with no `notes.md` shows "Release-wide notes not written yet.", so run `release-page` before merging.
- **Style:** `pnpm check:style` covers `notes.md`. Component files are exempt, like `api/`.
- **Frontmatter:** quote `cut_at` (`'2026-10-14'`) and `commit`; unquoted YAML turns them into a date or a number and the build fails schema validation.
- **Preview with fixtures:** `tests/fixtures/releases/` holds two sample sprints: `202610-s1` (candidates only) and `202610-s2` (candidate, release and hotfix). Run `cp -R tests/fixtures/releases/* src/releases/ && pnpm build`, open `dist/releases/index.html`, `dist/releases/202610-s1/index.html` and `dist/releases/202610-s2/index.html`, then `rm -rf src/releases/2*`. Never commit anything under `src/releases/` except `.gitkeep` from a fixture run. With no releases, `/releases/` shows "No releases have been published yet." and the build warns that the `releases` collection is empty; that warning is expected.

## Security status

`/security/status/` shows, for each component, its SonarCloud ratings and how long ago each security check last ran on `main`. The code scan and secret scan run in the same workflow run, so they share one row (`SCAN_GROUPS`).

- **Never publish findings.** The site is public. Show no counts, CVE or advisory IDs, alert titles, file paths, package names, run links, run results, release tags or commits.
  - Use only the ratings in `SONAR_METRICS`: quality gate, security, reliability, maintainability and coverage. Never add the `vulnerabilities`, `bugs`, `code_smells` or `security_hotspots` metrics.
  - `src/lib/security-status.mjs` writes allowlisted fields and values only, and its tests check this.
- **Data.** `scripts/fetch-security-status.mjs` runs in `deploy.yml` before the build and writes `src/data/security-status.json`, which is git-ignored.
  - It reads code scanning analyses on `main` with a GitHub App token, and SonarCloud ratings from the public SonarCloud API with no token.
  - It uses Node built-ins only, because it runs before `pnpm install`.
  - It always exits 0, so a failed fetch never stops a deploy.
  - `deploy.yml` also runs daily on a schedule. GitHub turns off schedules in public repos after 60 days with no activity; switch it back on in the Actions tab.
- **GitHub App.** It has one repository permission, Code scanning alerts: read. It is installed only on the repos in `src/config/security-status.config.mjs`. The deploy workflow limits each token to the repos with `scans` on (`scripts/security-status-repos.mjs`), and skips the token when that list is empty.
  - The client ID is the Actions variable `SECURITY_STATUS_APP_CLIENT_ID`, and the private key is the secret `SECURITY_STATUS_APP_KEY`.
  - Without them, the token step is skipped and the page shows no dates.
  - Owner: the DevOps lead. Rotate the key once a year, or when someone with access leaves.
- **Switching a report off.** Set `sonar` or `scans` to `false` in `src/config/security-status.config.mjs`, or set the Actions variable `SECURITY_STATUS_DISABLED` without changing code.
  - The variable takes comma-separated `repo`, `repo:sonar` or `repo:scans` entries.
  - After changing it, use "Run workflow" on the deploy workflow.
  - The variable can only switch reports off. A repo must be in the config file to appear.
- **Ages.** The page shows scan ages ("1 day ago"), worked out at build time and again in the browser. `SCAN_AGE_DAYS` sets the badge colours: green up to a week, blue up to a month, amber after that.
- **Preview.** Run `mkdir -p src/data && cp tests/fixtures/security-status/security-status.json src/data/ && pnpm dev`. With no file, the page lists the components and says the ratings and scan ages are shown on the published site.

## Implementation plans are temporary

A plan markdown is scaffolding for work in flight, not documentation. **When the
work it describes has shipped, delete the plan in the same PR that completes it.**

- Plans live at the repo root as `*-PLAN.md` / `*-plan.md` while the work is open.
- Do not leave a shipped plan behind with a stale `Status:` line — every root plan
  in this repo's history said "not executed" long after it had, in fact, executed.
  A stale plan is worse than no plan: the next reader treats it as pending work.
- The content is the record. Anything worth keeping from a plan (a decision and
  its reasoning, a rollback procedure, a gotcha) belongs in the docs themselves,
  in `CLAUDE.md`, or in the PR description — not in a file that outlives its job.
- **Exception:** dated records under `docs/superpowers/plans/` and
  `docs/superpowers/specs/` are a deliberate point-in-time archive, and one of
  them is referenced above as the live dual-domain runbook. Leave them.

Before opening a PR, check: does this PR complete a plan? If so, `git rm` it.

## Writing register

Knowing about Blue Dots and Explore make the case for Blue Dots; Getting Started, Start your Deployment and API Reference describe what exists. Keep advocacy out of pages a reader executes — a Guide should say what happens and what to do, not why the idea is good.

## Figures have one owning page

A headline figure is stated once and linked from everywhere else. Restating a number copies it and lets the copies drift.

| Figure | Owner |
|---|---|
| Pilot outcomes — jobs surfaced, discovery time, conversion, cost per interaction | `explore/pilots` |
| ₹87,500 crore and its derivation | `explore/economics` |
| Field observations — proximity, ratios, employer response, women's assurances | `explore/learnings` |
| Time to create a blue dot (2–3 minutes) | `about/the-blue-dots-approach` |
| PwD campaign — Feb 2026, 1 lakh+ needs in 10 days, ₹10 per interaction | `explore/beyond-livelihoods` (Purple Dot section) |
| Google Maps price list, measured maps usage on live instances, cost examples | `about/maps-and-location` |
| Map scale test results (#896), marker-cap tuning, Google API latency | `deploy/configure/maps` |
| Domains, their participant types and their status | `about/key-concepts/networks-domains-instances` |
| Running cost, setup sizing and capacity: example costs, cloud comparison, SMS / Voice AI / maps costs | `about/cost-and-sizing`. Figures come from the [cost calculator](https://cost-calculator.bluedotseconomy.org); refresh them when the calculator's rate card changes |

Terminology: use **MSME**, not SMB, outside the Brown Dot sector naming.

## Naming: platform, blue dot, domain, colour

- **Blue Dots** (plural, capitalised) is the platform and programme.
- **a blue dot** (lower case) is the generic thing a person, organisation or service publishes: a short listing that says what they need or offer, placed where they are. Explain the name once where it is introduced: on a map app, your own location is shown as a blue dot; a listing does the same for you, so people nearby can find you. Never shorten it to "a dot".
- **domain** is a sector: jobs, education, disability, tourism and so on. Use "domain", not "network", in prose. The code calls a domain a *network* (`network.json`, `NETWORK_ID`, `network_id`, `/network/` API paths); keep those identifiers as they are and, on technical pages, say once that the code calls it a network.
- **participant type** is a role inside a domain (seeker, provider, student, tutor). The code calls these *domains* (the `domains` array in `network.json`, `SERVED_DOMAINS`); keep the identifiers and say once what they mean. Never call a participant type a "domain" in prose.
- **Colour names the domain.** Each domain gives its blue dots a colour: Yellow Dot (education), Purple Dot (disability) and the rest. Jobs keeps the original blue. Where jobs must be told apart from the generic term, write "the Blue Dot (jobs) domain" or "the jobs domain". Lifecycle states are colour-neutral ("Verified", "Live").
- **Minimum standard:** the profile schemas in a domain's `network.json` are the *minimum standard* for a blue dot of that colour. Link it wherever a domain's fields are described: `https://github.com/Blue-Dots-Economy/signals-dpg/blob/main/examples/schemas/<folder>/network.json` (folders `blue_dot`, `yellow_dot`, `purple_dot`, `orange_dot`). Pink, Green and Brown have none yet; say so.
- Product UI strings are per domain and are quoted as they appear.

Blue Dots is not a jobs product. Jobs (Blue) is the first live domain and the source of all pilot evidence; the pilot pages (`explore/pilots`, `explore/learnings`, `explore/economics`) stay as the factual record of it.

| Colour | Sector | Status (use these labels) |
|---|---|---|
| Blue | Livelihoods for youth (jobs) | Live, piloted |
| Yellow | Education avenues and services | Domain defined |
| Purple | Economic participation of persons with disabilities | Domain defined |
| Orange | Tourism | Domain defined |
| Pink | Women's labour-force participation | Possible |
| Green | Farming efficiency | Possible |
| Brown | Growth for SMBs | Possible |

"Domain defined" means a minimum standard (`network.json`) exists in Signals-DPG `examples/schemas/`. Scenarios for "Possible" dots use "could" or "for example"; make no outcome claims for any dot except Blue. On the public site, name domains by colour and sector only — no partner brand ids, internal ids or unpublished district names.

### Scenario bank

Generic pages (landing, Knowing about Blue Dots, Use Cases) name at least one non-Blue dot and draw examples from this table rather than inventing new ones. Pages that document the real `blue_dot` schema keep it and say other domains work the same way.

| Dot | Scenario | Who agrees before contact |
|---|---|---|
| Blue | A young person registers by phone call in their language. A nearby employer with a vacancy sees the profile and sends an interview invite. A skilling centre has verified the profile. | The young person accepts before their number is shared. |
| Yellow | A Class 12 commerce student asks for help with accounts. A tutor who teaches Class 12 commerce and will travel up to 5 km sends a connect request. A school or NGO helps students sign up. (Use subject tutoring or career counselling — tutors can't offer admission guidance in the schema.) | The student accepts. |
| Purple | A person with a locomotor disability asks for a wheelchair and for help finding work. Providers in the same city who serve that disability see the request: an NGO that gives devices, and a training centre. A disabled persons' organisation (DPO) helps them register. (Matched by city, not distance.) | Either side sends a connect request; the other accepts. |
| Orange | A homestay owner or a folk artist lists what they offer, with area, languages and price band. A tourism body verifies the listing. Visitors find it in the app and call the number shown. | Not needed — the listing and number are public on purpose. |
| Pink | A woman who stitches blouses at home lists her work; nearby boutiques see it; her self-help group (SHG) vouches for her. Or: a woman who could work if she had childcare finds a crèche near home. | She accepts. |
| Green | A farmer needs a tractor for two days or a soil test. A nearby custom hiring centre or soil-testing lab sees the request. A farmer producer organisation (FPO) helps farmers sign up. | The farmer accepts. |
| Brown | A kirana shop needs a regular supplier of packaged atta. Nearby wholesalers see the request. A trade association helps members sign up. | The shop accepts. |

Organisations that sign people up and check their details: skilling centres and ITIs (Blue); schools, colleges and education NGOs (Yellow); DPOs and disability NGOs (Purple); tourism bodies (Orange); SHGs (Pink); FPOs and KVKs (Green); trade associations (Brown); government departments (any dot). Use this list instead of a jobs-only one.

## Plain language

Write for a reader who is not technical: a block officer, an NGO worker, a Class 8 reader. Scope: R1–R8 everywhere; R9–R10 in Knowing about Blue Dots and Explore. Exempt: fenced code, YAML, voice-prompt text, component names and imports, `api/` pages, attributed quotes, quoted UI strings, organisation names. Page titles and frontmatter `description` are in scope.

1. **Say literally what happens.** "rails" → "the same open-source software and data rules"; "digitally dark" / "invisible" → "not listed anywhere online"; "surfaced" → "found"; "closes the gap" → "helps them find each other"; "signal of intent" → "a short listing that says what someone needs or offers". One literal UPI comparison on the DPG page is fine.
2. **No rhetorical flips** ("not X, but Y", "isn't just X", "Not X. Not Y. Not Z."). State the positive claim.
3. **No aphorisms, slogans or rhythmic triads.** Real lists of three are fine.
4. **Concrete nouns.** Avoid *discoverability, local intelligence, density, proximity value, demand and supply* unless defined on the page. Say who, what and where.
5. **Paragraphs** at most 4 sentences or about 80 words, at most one bold phrase. **At most one em dash per paragraph.**
6. **Headings** in sentence case, saying what the section contains — not headline style ("Local discovery, solved").
7. **Numbers:** `₹87,500 crore` (never `cr`); lakh/crore for Indian figures with the international figure on first use for counts ("1 lakh (100,000)"), but not for the ₹87,500 crore headline; don't mix million and lakh on a page; `US$ 3 trillion`, not `$3 Tn`; "under 2 days" in prose (symbols are fine in StatCards). Figures follow the owner table above.
8. **Quotes are real or labelled.** A first-person quote has a source or is labelled "Example". "Possible" dots get no outcome quotes.
9. **Reading level:** at most 3 sentences over 25 words per page. Expand ITI, SHG, FPO, DPO, PwD, MSME, KVK, DPI, DPG on first use per page. Indian/British spelling (colour, organisation, programme); don't italicise Indian words.
10. **Active voice** ("The coordinator checks the profile"). Technical pages may use the passive for system behaviour.

Don't over-correct: "paradox of proximity" is the programme's named concept (define it once, plainly); keep literal consent statements ("Phone numbers are shared only after both sides agree"); keep "by design" / "deliberately" where a reason follows.

`pnpm check:style` enforces the mechanical part (Tier 1 phrases must be absent; `--review` lists Tier 2 phrases for a person to judge). Exceptions go in `.style-allow` with a reason.

## Before merging

CI builds only on push to `main` — pull requests are not built. Run `pnpm build && pnpm check:links` locally before every merge; a broken build on `main` leaves the site silently on the old version.

## Dependency overrides

`overrides` in `pnpm-workspace.yaml` are floors for vulnerable transitive packages flagged by GitHub code scanning (Trivy). Each is scoped to the major already in use (`pkg@3: ^3.x.y`). Drop one when nothing in the tree resolves below its floor without it.

- `fast-uri@3`, `form-data@4`, `js-yaml@4`, `nanoid@3`, `postcss@8`, `source-map-js@1`, `http-cache-semantics@4` — in-range patch floors. `form-data` is needed because `httpsnippet` (via `starlight-openapi`) pins it exactly to `4.0.4`.
- `postcss-selector-parser@6: ^7.1.6` — the one cross-major override: no 6.x fix exists. `postcss-nested` 6 (via `@expressive-code/core`) gets v7; its selector API is unchanged. Remove once `@expressive-code/core` depends on `postcss-nested` 7. It also forces any future v6 user onto v7.

After changing `overrides`, run `rm -rf node_modules && pnpm install`: installing over an existing `node_modules` can report "Already up to date" without applying them. CI installs with a frozen lockfile, so the lockfile must carry the `overrides:` block.

Two build warnings are expected since Astro 7.3: `The collection "i18n" does not exist or is empty` and `Entry docs → 404 was not found`. Starlight looks up both and falls back to its built-in translations and 404 page.

`starlight-openapi` stays on 0.26.x: 0.27 changes heading levels on API operation pages.

## PhaseTimeline links

`starlight-links-validator` cannot see `PhaseTimeline` hrefs (they sit in a JSX expression). Run `pnpm check:paths` after `pnpm build` when you change a page that uses one.
