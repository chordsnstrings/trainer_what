# Claude handoff

## Work in progress

### Status at 08:11 UTC on 11 December 2026 (Claude): trainsyou and ARKS droplets shut down and snapshotted (not deleted); pre-deletion checks done; trainsyou DNS removal waits on approval; ARKS deletion blocked

**Owner, 11 Dec, in order:**
1. "pause trainsyou billing on digitalocean for now"
2. "also understand what projects are running and how much each is costing me every month"
3. "shut it down"
4. "no, i need to see one thing how much digitalocean is spending and find out how much each project is costing."
5. "let's stop arks AI platform as well with a snapshot"
6. "how much did we reduce from the billing so far."

**Done:**
- Droplet `gymmembership-8fc22b34edcc` (`604067976`, blr1, `s-2vcpu-4gb`) was shut down gracefully at 07:22 UTC (action `3612704404`). Just before, it served `04ecf36`. trainsyou.com is offline.
- Snapshot `trainsyou-pause-2026-12-11` (id `258920265`, 44.11 GB, blr1, needs an 80 GB disk) completed at 07:35 UTC. It costs about USD 2.65/month.
- **ARKS AI Platform (another project in the same account):**
  - Droplet `arksai` (`577088981`, blr1, `s-2vcpu-4gb`, IP `159.89.172.210`) was shut down gracefully at 07:34 UTC (action `3612723603`).
  - Snapshot `arksai-pause-2026-12-11` was started at 07:34 UTC (action `3612724844`).
  - Its managed database `arksai-db` (PostgreSQL 16, 1 GB, USD 15.15/month, 8 daily automatic backups) keeps running: a managed database cannot be switched off.
  - The old snapshot `arksai-android-sdk-2026-06-22` (6 GB, USD 0.36/month) is unchanged.
- **Saving so far: none.** Both powered-off droplets are still billed USD 24/month each, and the snapshots add about USD 2.65/month plus the ARKS one.
- **Pre-deletion checks (read-only workflow, 07:59–08:15 UTC):**
  - **Snapshots:** both pause snapshots are available in blr1 with an 80 GB minimum disk.
    - `258920265`: trainsyou, 44.11 GB, about USD 2.65/month.
    - `258920418`: ARKS, 54.28 GB, about USD 3.26/month.
    - Neither droplet has volumes, backups or a reserved IP.
  - **trainsyou: no blockers.** Steps, in order:
    1. Remove only the A records `@` (`1833709320`), `*` (`1833709324`) and `www` (`1833709327`) in the trainsyou.com zone.
    2. Keep the zone itself. 101domain delegates the domain to DigitalOcean's nameservers, so deleting the zone would let anyone claim it.
    3. Wait at least 30 minutes (TTL 1800).
    4. Confirm public DNS no longer returns `64.227.151.196`.
    5. Re-check that snapshot `258920265` is available.
    6. Run a plain `DELETE /v2/droplets/604067976`. Never use `destroy_with_associated_resources`: it lists the pause snapshot as an associated resource.
    - **Afterwards (owner):** remove `64.227.151.196` from the Namecheap API whitelist. There is no Namecheap credential here, and this repo is public and names the API user.
    - **Cannot be fixed from here:** coach custom domains with an A record to that IP, or a CNAME to `gymmembership.64.227.151.196.sslip.io`. The domain list exists only inside the snapshot.
  - **ARKS: blocked.**
    - **DNS:** `arksai.studio` (apex, `www`, `*.apps`) still points at `159.89.172.210`, in a DigitalOcean account this token cannot see. The public repo `chordsnstrings/arksai` names that account `marketing.gicbd`. Deleting the droplet would release the IP, and a new holder could serve those names and obtain certificates for them.
    - **Standing rule:** the ARKS repo records a 2 Jul 2026 rule that automation must never destroy `577088981` or snapshot `233935491`.
    - **Data:** the ARKS app keeps its data in SQLite on the droplet, so snapshot `258920418` is its only copy. `arksai-db` holds only `defaultdb` (backups about 34 MB) and looks idle at USD 15.15/month.
  - **Also found:** `fleetkeel.com` and `fleetmirror.com` are delegated to DigitalOcean nameservers at 101domain, but no DigitalOcean account holds a zone for them. Anyone could add them to their own DigitalOcean account.
  - **CI:** `verify-release.yml` will fail on the next push to `main` while trainsyou is offline. Nothing has run since the shutdown.
  - **Current state:**
    - The owner approved removing the three trainsyou.com A records; they were removed at 08:12:29 UTC (HTTP 204 each). The zone and its 3 NS records are kept.
    - **To restore the records:** A `@`, `*` and `www`, TTL 1800, pointing at the new droplet's IP.
    - **Checked at 08:43:50 UTC:** public DNS (Google and Cloudflare DoH) returns no A record for `trainsyou.com`, `www` or a random label. Snapshot `258920265` is available (blr1, minimum disk 80 GB, 44.11 GB). The droplet is off.
    - **Next:** delete droplet `604067976` with a plain DELETE. It waits on the owner's approval.
    - ARKS is unchanged. Full workflow output (session-local): run `wf_2a361de9-41e`.
- The droplet had no backups and no earlier snapshots. Its database lives on the droplet.

**Not done (held after message 4):** deleting either droplet. A powered-off droplet is still billed at USD 24/month. DNS is unchanged: A records `@`, `*` and `www` point to `64.227.151.196`, and the TXT records remain.

**Options for the owner:**
- **Turn it back on:** the droplet `power_on` action. Everything returns as it was.
- **Stop the charge:**
  1. Confirm the snapshot completed.
  2. Delete the droplet.
  3. Remove or repoint the three A records, so a reused IP cannot serve trainsyou.com.
  - To restore later: create a droplet from the snapshot in blr1, then point the A records at its new IP.

**While trainsyou is offline:** `verify-release.yml` fails after any push to `main`, because production is unreachable.

**DigitalOcean costs:** the run-rate is computed from the 11 Dec invoice data at list monthly prices, including 5% UAE VAT. It is about USD 376/month (USD 358 before VAT).
- Fleet Dashboard $78.67
- Musclit $75.79
- spamanagement $48.66
- ARKS AI Platform $41.48
- BinanceCalendar $41.10
- UAE ASP $26.40
- GymMembership (trainsyou) $25.20
- AfterTheBell $21.17
- GridPro $12.61
- Mehrin $5.26
- Six empty projects cost nothing.
- Invoices: Nov $280.25, Oct $295.07, Sep $232.29, Aug $208.90; December to date $138.49.
- Unassigned databases are counted under their projects (Fleet, UAE ASP, ARKS), the old ARKS snapshot under ARKS, and Spaces under Musclit.

**Next action:** the owner's choice above. Do nothing further to the droplet without it.

### Status at 04:09 UTC on 7 November 2026 (Claude): Kamran phone-audio audit done (read-only); records pushed as draft PR #110; waiting on the owner's phone check and go-ahead

**Request (5 Nov):** "The Kamran voice on the marketing page when responding uses internal phone speakers as opposed to phone speakers. Is that a bug? Audit, explain".

**Finished:**
- A read-only audit: eight agents, then three reviewers, each returning "partly holds", with their corrections applied.
- The record is in `docs/features/kamran-assistant.md` ("Phone audio routing audit — 5 November 2026"), plus the 5 November entry of `docs/COMPLETION_STAGES.md` and `docs/PROJECT_MEMORY.md`.
- No code changed and nothing deployed.

**Answer given to the owner:**
- **Yes, a real problem caused by our design.** The microphone stays open during replies (since PR #61), and on iPhone that makes every reply call audio. Earpiece or loudspeaker depends on the iOS version.
- **Also a source-derived repeat-call failure on WebKit:** `"ambient"` is left set after a call.
- **Recommended:** Stage 1 clean-up, then Stage 2 iPhone half-duplex replies behind a flag.

**Waiting on the owner:**
1. **The phone check:** device, iOS version and which app opened the link; the cover test (top slot vs bottom grille); whether volume up stops above zero; crackle; and a second call in the same tab.
2. **Go-ahead** to build Stages 1 and 2.
3. **The Facebook items** in the entry below, unchanged.

**Records pushed (7 Nov):**
- The owner replied "Push". The branch went up with `--force-with-lease` over the old merged tip `db88500`, which had the same tree as main's `04ecf36`.
- Draft PR #110 (docs only) is open and watched. It has no checks because `check.yml` skips pull requests that touch only `docs/**` and `*.md`. GitHub reports it mergeable (clean).
- Merging it is the owner's call, like the earlier records PRs.

**Next action:** on the go-ahead, build Stage 1 and the flagged Stage 2 on a branch, with the unit tests and `marketing-call-check`, then a device check. Deployment still needs its own go-ahead.

### Status at 14:16 UTC on 3 November 2026 (Claude): Connect Facebook is live (dormant); waiting on the owner's Super admin settings and Meta steps

**What it is:** the owner's 3 Nov request, "Page numbers + own estimate". A trainer connects their Facebook Page on Followers & growth, right under Connect Instagram. We read its followers and recent engagement once and keep the numbers only. A separate Facebook estimate uses sourced figures (version `2026-11-03`). A pre-approval test mode lets listed coach addresses use both Meta connections before review. The stage record is the 3 November entry of `docs/COMPLETION_STAGES.md`.

**Live:**
- PR #108 is squash-merged as `50c01ba`. CI on its head was 8/8 green, after one test-cleanup fix found by CI's PostgreSQL job. `main`'s run passed. Live since 13:27:20 UTC.
- Records PR #109 is merged as `04ecf36`, and production serves `04ecf36` (release header checked at 14:16 UTC).
- HTTP live checks: the Facebook check passed 16/16 at 14:16 UTC (dormant: `availability.facebook` false; deletion instructions present; no Facebook section or sources on `/methodology` or in `llms-full.txt`; the trainer Facebook and Instagram APIs answer 401 without a session). The four marketing pages passed 40/40 at 13:29 UTC on `50c01ba` and were not re-run.

**Owner's request at about 14:00 UTC, "just update the facebook settings through admin for me": not possible from a cloud session.**
- Super admin needs a signed-in super-admin session with two-factor, and the app has no admin API token an environment could hold.
- The App secret exists only in Meta's dashboard, and credentials pasted in chat must not be used.
- Claude gave the owner the values to enter (list below).

**Not visible from outside:** whether the settings are saved. Public availability stays false until Meta approves, and the trainer endpoints need a session. The card result after the first sign-in, or the `?facebook=` outcome in the address it returns to, will show it.

**Waiting on the owner** (`docs/features/meta-app-review.md`):
1. **Super admin → Settings → Facebook Pages (follower estimates):**
   - App ID `2335071867263863` ("trainsyou social login", the same Meta app as Instagram App ID `2881563462229057`);
   - App secret (App settings → Basic), pasted by whoever has dashboard access;
   - Redirect URI `https://trainsyou.com/api/v1/trainer/facebook/callback`;
   - Configuration ID `1420000509847051`;
   - Test workspaces: the owner's coach address;
   - "Meta app review approved" stays off until Meta approves.
   Save it switched on, then Test connection. Add the same address to Instagram's test workspaces.
2. **One sign-in** through each button on Followers & growth, by someone with a role on the Meta app.
3. **One App Review request** in that app for `pages_show_list`, `pages_read_engagement`, `public_profile` and `instagram_business_basic` (not `email`), with Business Verification and a screen recording per permission (scripts in the checklist).
4. **Sign-off** on the Facebook figures (the PR #108 table).
5. **Privacy:** an owner-approved privacy-policy paragraph about Facebook and Instagram data (proposed in the checklist; `/privacy` is a versioned legal document).
6. **Earlier:** whether to merge draft PR #107 (another session's records).

**To confirm at the first sign-in:** whether comment totals need `pages_read_user_content`; that `?code=` comes back; which Pages `/me/accounts` lists.

**Next action:** when the owner reports what each card shows (or the `?facebook=` outcome), check it and fix forward if needed.

### Status at 03:20 UTC on 29 October 2026 (Claude): marketing revamp phase 1 is live and checked; done

**What it is:** phase 1 of the marketing revamp (`/`, `/trainer-brain`, `/demo`, `/pricing`), as the owner chose on 27 Oct ("Go with your recommendation"; each phase is its own PR, "checked and deployed"). The full record is the 28 October entry of `docs/COMPLETION_STAGES.md`.

**Finished:**
- **PR #105** is squash-merged as `2ef5757` (00:45 UTC). CI on its head and `main`'s run 40791425940 and 40796153241 both passed.
- **Live since 01:32:49 UTC.**
- **The HTTP-only live check of the four pages passed** (40 checks, 0 failures).
- **The wider live sweep found no blocker or major problem:**
  - 39 of 39 sitemap pages, `?lang=ar`, and 24 app and sign-in entry points return 200 with their root marks;
  - all 64 static assets return 200;
  - the off switch is not set.
- **The records** went into this branch's PR #106 (the owner allowed the force-with-lease push of the branch restarted from `main`).

**Production flags now** (from `/api/v1/public/platform`): model, nutrition, meal photos, voice, custom domains and WHOOP are on; payments, payouts, Instagram, Zepp and frontier are off. Visitors see "Not on yet" on publishing and payments.

**For the owner** (none caused by this release):
- Production sends no `Strict-Transport-Security` header, though `infra/Caddyfile.example` sets one.
- `/api/` responses expose `x-middleware-rewrite: http://api:4000/...` (from `apps/web/proxy.ts`).
- The showcase CSS now loads on every surface (+21% of global CSS), as planned. A marketing route group is the phase 2 or 3 fix.
- The FYI decisions are in PR #105's description and the stage entry.

**Next:** phase 2 (every other page) and phase 3 (Arabic, tracking, A/B) wait for the owner.

**Waiting on the owner:** nothing for phase 1. Delete the stray `/oq-daily.log` when convenient.

### Home page as the owner's HTML design: live since 22:47 UTC on 25 October 2026 (Claude, checked 04:10 UTC on 26 Oct)

**Live.**
- PR #97 (the WHOOP check's Dubai clock fix plus records) merged as `3142b59`.
- `main` run 40237821779 passed at 22:38 UTC on 25 Oct, and "Verify serving release" (run 40241155496) passed at 22:47 UTC.
- The live release header is `3142b594da68c3a01a6cbc8fdb5846ceeb5c1ca2`. It carries #96 (the owner's HTML design) and #97.
- At 04:10 UTC on 26 Oct, `https://trainsyou.com/` answered 200 (142 KB) with the design's `.tyh` markup, the title "AI Coaching Platform for Personal Trainers | trainsyou", and `data-mk-motion="always"`.
- **Not recorded as done:** the planned post-deploy comparison (the live home check, the crawl and the route snapshot against the pre-deploy snapshot). Run it next if a full live check is wanted.
- No PRs are open.

The rest of this section is the 25 October record, kept as written.

#### 25 October record: merged, deploy blocked by a pre-existing WHOOP check, fix PR next (Claude, 21:20 UTC)

PR: [chordsnstrings/trainer_what#96](https://github.com/chordsnstrings/trainer_what/pull/96). The owner approved it on 25 October: "Approved but Make sure that nothing form the implementation stop working". Squash-merged as `af457bde92cdab27cee3598c16d408cbb7b6e014` on `main` at about 21:00 UTC. Its tree is identical to the checked PR head `d852870`.

**Not live yet.** The live release is still `e4e2f8c`.

**Why:** `main` run [40233449380](https://github.com/chordsnstrings/trainer_what/actions/runs/40233449380) failed in `subscriber-ui`, at the WHOOP journey (`whoop-training-check.mjs:278`, waiting for the workout start). The host deploys only after a green `main` run.
- **Cause, pre-existing and time-dependent:** `seed-demo.ts` schedules the member's programme from Dubai's date, but the check's browser uses the runner's UTC clock. Between 20:00 and 24:00 UTC, Dubai is a day ahead, so Today shows a rest day with no start button.
- **Evidence:** reproduced 3 of 3 times locally on `af457bd`; the baseline `e4e2f8c` fails at the same line; a probe screenshot showed "Rest day · Next: Strength foundations · Tomorrow".
- **Fix:** `timezoneId: "Asia/Dubai"` on the check's browser contexts, as `capture-app-views.mjs` already does. The full WHOOP journey then passed 2 of 2 times locally at about 21:15 UTC.
- Re-running jobs would not help before 00:00 UTC, and Claude gets a 403 on re-runs anyway.

**Running now:**
- [PR #97](https://github.com/chordsnstrings/trainer_what/pull/97) with that fix, the release records, and a correction (GSAP runs only on `/` but downloads on every page with the shared bundle, about 42 KB gzip, about 5 %);
- the rest of `main` run 40233449380 (`application`, `postgres-and-container`, `ux-spacing`);
- `scripts/watch-release.sh` in the session, polling `https://trainsyou.com/api/v1/ready` for `af457bd`. It needs a new target once the fix merges.

**Done for the live check:**
- the pre-deploy snapshot: the crawl (39 pages, 41 links, clean) and 28 other routes;
- a 44-check HTTP-only home check, which passed against the local build of `af457bd`.

**Next action:**
1. Get the fix PR's CI green and merge it.
2. Watch the new `main` run, the deploy and "Verify serving release".
3. Run the live home check, the crawl and the route snapshot, and compare them with the pre-deploy snapshot.
4. Record the result here and in `docs/COMPLETION_STAGES.md`.

**PR CI:** all 8 jobs green on `ddd3127` ([run 40197740852](https://github.com/chordsnstrings/trainer_what/actions/runs/40197740852), 14:05 UTC) and again on the final head `d852870` ([run 40200671984](https://github.com/chordsnstrings/trainer_what/actions/runs/40200671984), 14:39 UTC, docs only):
- application;
- postgres-and-container;
- homepage-call;
- subscriber-ui;
- ux-spacing;
- daily-workflows;
- compose-topology;
- wildcard-edge.

The PR merged cleanly and had no review threads.

The owner asked for three things:
- check the current implementation;
- build the home page from their uploaded HTML;
- review it for SEO, LLM SEO and conversion.

Their answers:
- **Checks:** a full check.
- **Design:** "Exact copy of the HTML", with its GSAP 3D scroll motion.
- **Additions:** none.
- **Release:** a PR first, and the owner approves before any merge or deploy.

Branch `claude/confident-wozniak-n32to1`. The record is `docs/HOME_DESIGN_2026-10-25.md`, the stage entry is in `docs/COMPLETION_STAGES.md` (2026-10-25), and the standing rule is in `docs/PROJECT_MEMORY.md`.

**Checks of the current implementation, before any change (`e4e2f8c`):**
- typecheck passed;
- `npm test`: 1,964 passed, 0 failed, 1 skipped;
- build passed;
- live crawl of 39 pages and 41 links: clean;
- `main` CI for that commit: green.

**What was built:**
- `components/marketing/home-design.tsx`, `home-design-runtime.tsx` and `app/home-design.css`:
  - generated from the file, with the `tyh-` prefix and every rule scoped under `.tyh`;
  - GSAP 3.15.0, used on `/` only;
  - the design's Inter self-hosted, and its Pace lockup.
- The registry home entry carries the design's words. The JSON-LD adds SoftwareApplication, a HowTo from the 3 visible steps, and speakable selectors.
- Robots on indexable pages gets `max-image-preview:large` and `max-snippet:-1`.
- Two visible additions: an "Analytics preferences" footer control (consent withdrawal) and `overflow-x: clip`.
- The meta description is trimmed to 155 characters.

**Verification on this head:**
- Fidelity against the owner's file, at 4 widths with and without motion:
  - all 745 elements match in tag, class, text, links and attributes;
  - computed styles match apart from 33 `start`/`end` equivalents;
  - reduced-motion screenshots differed by 0 pixels before the footer control and now differ only on the copyright line;
  - the motion differences equal the file's and the build's own raster noise.
- The behaviour check passed.
- typecheck, build, and `npm test` (1,964 passed, 0 failed, 1 skipped) all passed.
- These local checks passed: CI's `run-browser-check`, the homepage call check, marketing motion (journey 209/209 and site-wide), and the brand check for all public pages and the 8 home checks.

**Pre-existing local-check failures, identical on the baseline and not this change's:**
- brand and RTL sign-in waits for `/trainer` while the seeded coach lands on `/admin/settings`;
- dark workspace logo, member-app and coach-site dark-mode expectations;
- `onboarding-presence` contrast of 4.30:1;
- the dark check fails only on member-app screens.

**Waiting on the owner:** nothing required.
- Optional: the conversion items they declined for now (social proof, a card-fee line, the claim-your-address field).
- Optional: a later cleanup of the dormant previous-home code.

**Left by the session (owner may delete):** two empty files, `/rtl.log` and `/dark.log`, at the container root. A misgrouped shell command created them, and the safety check blocked removing files at `/`.


### Hero "trains" sweep — live, 23 October 2026 (Claude, 06:45 UTC)

Owner: "Hero trains highlight had to be there". The Phase 3 sweep went back in, exactly as built on 22 Oct:
- `.mk-mark::before` holds the fill; `@keyframes mk-sweep` grows it with `scale: 0 1`, once, 420 ms after a 120 ms delay, from the left;
- the static test is in `tests/marketing-motion-sitewide.test.ts`.

Checks run:
- node 123/123;
- `npm run build`;
- browser check, 6 of 6 cases: 390, 1366 and `?lang=ar` at 390, each with no preference and with reduce. In each it plays once, rests with the Pace fill and ink text, and CLS is 0;
- LCP over 10 loads per width: median 400 ms (390) and 524 ms (1366). Both are below the 22 Oct "before" medians, so the earlier +192 ms was noise.

**Live since 06:36 UTC on 23 Oct** as `df12b532490ad71d877763c4115793999ca84572` (PR #94, together with the allow-all tool settings).
- `scripts/watch-release.sh` reported LIVE.
- The live home page links the CSS chunk that carries `mk-sweep`, and its H1 has `<span class="mk-mark">trains</span>`.

**CI note:** the main run for the records commit `9edc68c` (#93, docs only) failed once in `run-browser-check.mjs`.
- The failing assertion: "member app 390x844: the bar covers the end of the page (content ends at 758.5, bar starts at 638.1)" (`assertConsentBar` in `scripts/browser-completion-check.mjs`).
- The same code passed on every other run that day (PR #92 and #94, main `ca93c63` and `df12b53`), so it is intermittent.
- The likely cause is a race: the `.consent-bar-space` spacer gets its height from a `ResizeObserver` after mount, and the check scrolls to the bottom 250 ms after the bar's rise.
- **If it recurs:** make the check wait until the spacer's height equals the bar's before measuring, or give the spacer its height on first render.

### Tool permissions — 23 October 2026 (Claude)

Owner: "Always allow all tool usage. It's taking too long".
- `.claude/settings.json` now allows every tool. That covers Bash, Read, Edit, Write, Glob, Grep, web fetch and search, agents, workflows, skills, and the GitHub, Claude Code Remote and Claude Docs connectors.
- The three earlier release-watch rules are kept.
- Cloud sessions cannot use bypass mode. For no prompts at all, the owner should also pick **Auto** in the mode dropdown next to the prompt box.

### Marketing motion — live, 23 October 2026 (Claude, 05:05 UTC)

**Live since 04:25 UTC on 23 Oct.** Live release is `ca93c6380a34ed8f137e05999126d3fff1700736` (#92). It carries:
- #89, the motion work (`827fb2d`);
- #90, its records;
- #91 and #92, the CI time limits.

The "Verify serving release" run succeeded at 04:25:29 UTC. A live fetch at 05:00 UTC confirmed:
- `data-mk-motion="always"` on `/`, `/how-it-works`, `/pricing`, `/features` and `/earnings-calculator`. On `/` it appears twice: the `.mk` root and the assistant host.
- `<link rel="expect" … blocking="render">` on `/`.
- Nothing on `/login`.

**What shipped** (owner decisions: Variant B, hero additions, speed cost accepted):
- Short marketing motion now plays for every visitor. The pinned scroll scenes still follow reduce motion.
- Concept micro-animations on their own triggers.
- The hero CLS fix.
- An event-driven scroll-scenes loop with an idle stop.
- The "trains" sweep was reverted, so it is not live.
- Switch back with `MARKETING_MOTION = "device"` in `apps/web/components/marketing/motion-mode.ts`.
- Checks and details: the 2026-10-22 entry in `docs/COMPLETION_STAGES.md`. The switch rule is in `docs/PROJECT_MEMORY.md`.

**Why it took until 23 Oct:** three `main` runs on 22 Oct were cancelled by job time limits, with every test passing up to the cut-off.
- `apt-get` was downloading from a slow Ubuntu mirror (`azure.archive.ubuntu.com`, about 40 KB/s against 9.6 MB/s normally).
- The mirror had recovered by 03:05 UTC on 23 Oct (25 MB/s).
- #91 and #92 raised the limits: `application` to 75 min, and the other setup-heavy jobs to 30–40 min.
- The host deploys `main` only after that commit's `check.yml` push run succeeds (`approved_head` in `infra/digitalocean/common.py`).
- Claude gets a 403 on job re-runs. Only the owner can click "Re-run failed jobs".

**Waiting on the owner (optional):**
- Whether to cache CI's apt downloads, or trim the shared apt line, so a slow mirror cannot block deploys again.

**Next action:** none for this stage.

### Meal-photo estimates: switched on live after a passing Seed 2.0 Pro test — 20–21 October 2026 (Claude)

Owner asked why meal-photo upload doesn't work, noting that ModelArk has Skylark models with vision. No code or settings were changed. The feature is built (`apps/api/src/meal-capture.ts`, `estimateMealPhoto` in `packages/providers/src/food.ts`) but switched off live.

- **Switches off.** Super admin Settings show Application → `MEAL_PHOTOS_ENABLED=false` and AI model → `MODEL_VISION_ENABLED=false`. Both must be true.
- **Which model is used.** Meal photos use the one active AI model: profile `current-settings`, `seed-2-0-pro-260328` on ModelArk, whose image-input setting (`vision`) is false. There is no separate vision-model setting. The setting's help text says to enable it only for a model with confirmed image support, and image support with Seed 2.0 Pro has not been tested.
- **Per subscriber.** Each subscriber also needs Workout + nutrition membership, a completed food profile, and three consents: nutrition, AI, and separate photo analysis. Photo estimates count toward the 40-per-day subscriber AI limit, and their cost is billed to the trainer's AI fee (task `meal_photo_estimate`, which is not on the free setup list).
- **Option A tested, 21 October (owner supplied the photo and the ModelArk skill key).** The owner's photo (penne in a creamy sauce with sun-dried tomatoes, black olives and herbs) was run through the app's own `sanitizeMealPhoto` and `estimateMealPhoto` against `seed-2-0-pro-260328`, with the two switches set to on only inside that test process. Live settings were not changed.
  - The reply **passed the app's schema**: 4 items (penne in a creamy herb sauce ~380 g/620 kcal, sun-dried tomatoes, black olives, herb garnish), all marked uncertain, plus 4 follow-up questions and a note to review before saving.
  - It took 26.9 s, using 438 input and 1,726 output tokens (1,135 of them reasoning), about USD 0.0054.
  - Macro totals show as unknown until the subscriber fills in one null (the model left olive protein null instead of guessing).
  - Risk: output used 1,726 of the 2,500-token photo budget, so a busy plate could run out.
  - Skylark embedding vision returns vectors, not food names or nutrients, so it cannot do this task.
- **Switched on, 21 October (owner: "Turn it on for me").**
  - 01:55:34 UTC: AI model → `MODEL_VISION_ENABLED=true` saved (revision 2).
  - 01:55:35 UTC: Application → `MEAL_PHOTOS_ENABLED=true` saved (revision 8).
  - The active profile `current-settings` inherits these values (`INHERITED_KEYS`).
  - **Side effect, fixed:** a saved provider setting stays inactive until its last test matches the new revision (`isActive` in `platform-settings.ts`). All AI was therefore paused from 01:55:34 until Claude re-ran the AI model test, which verified revision 2 at 01:57:33 UTC (about 2 minutes, roughly 6 AM UAE).
  - Verified: as the test subscriber, `GET /api/v1/nutrition/captures` now returns `photosEnabled: true`.
  - That test client still has no nutrition entitlement or photo consents, so it cannot upload yet. A subscriber with workout + nutrition membership sees the option after granting photo permission.


### Subscriber CI and functional polish — implementation and release tracking, 20 October 2026

Owner approved the light subscriber concept: “better. let's get it done.” Base `526c0fbb61832a9b4a3445bb4de8b20cd38aa30f`; branch `work/subscriber-polish-2026-10-20`. The actual app now implements CI White/Ink/Paper/Pace, local Inter Display, measured contrast and restrained motion. WHOOP has dedicated recovery/rules views and separate connection/workout permission. Voice guidance has its own paid add-on journey; eligible monthly memberships have exact-amount upgrade review and payment confirmation. Ordinary workout edits and paused/running rest timers restore safely. Existing prescriptions, offline logs, nutrition, bookings and music remain connected. The latest request supersedes the historical prohibition on package changes. Prepaid terms retain their price/duration and use existing module passes; overlapping purchases and different programme lengths remain guarded.

Production build and TypeScript passed. The focused suite passes payment isolation, exact-price review, refusal versus unknown outcomes, post-dispatch read failure, workspace closure, repeated confirmation, reconciliation and workout restoration. Local browser checks pass actual recovery rules/consent/reload, standard/guided adjustment receipts, draft/paused-timer restoration, upgrade review/pending controls, Arabic layout and reduced motion. Rendered text minimums: recovery 5.31:1 (320/390/1280px), voice 5.87:1. Screenshots were inspected, including enlarged text; inherited switch sizing, canvas color and narrow notices were corrected. An initial full local run reached 1,950 tests (1,938 passed, 7 failed, 5 skipped): translation/directional/timing assertions and fixtures affected during edits were corrected and targeted checks rerun. Exact final-head CI is the release gate; no failed gate is waived.

Implementation and release are tracked in [PR #84](https://github.com/chordsnstrings/trainer_what/pull/84). Its release receipt records the final checked head, main SHA, CI results and exact serving proof; consult that receipt for current deployment status instead of treating this source checkpoint as a live claim. The first PR run passed subscriber UI, daily workflows, spacing/light-dark/Arabic, homepage calls and infrastructure checks, but PostgreSQL found that bigint prices arrive as strings. The eligibility comparison now normalizes and validates the database amount, with a regression covering both numeric and string prices and rejecting unsafe values. The corrected head must pass every normal gate before merge; the established main pipeline then verifies the serving release. No live purchases, voice/music generation or production test-account mutations were performed. Detailed scope and financial contract: `docs/SUBSCRIBER_CI_2026-10-20.md`. No physical-device acceptance or live-provider qualification is claimed.

### Daily UX workflows — live, 19 October 2026

Owner: “complete all.” Implementation, merge, deployment and exact serving verification are complete. The final release is **`f67ce8de69310b9eb6a9972919eb33769a165cda`**, [verified serving](https://github.com/chordsnstrings/trainer_what/actions/runs/39286492105) at **2026-10-19T16:42:26.4808131Z** with HTTP 200. [PR #79](https://github.com/chordsnstrings/trainer_what/pull/79) delivered the broad workflow audit, [PR #80](https://github.com/chordsnstrings/trainer_what/pull/80) completed website draft retention and phone action visibility, and [PR #81](https://github.com/chordsnstrings/trainer_what/pull/81) recorded the sanitized handoff. Application merge `b65051ae69798d7446a549eb7a22ef4eebc4683b` and checked PR head `e6f73759194f0fee79f4799e933aae99ad6c14bf` share tree `ef5289dfc550deb081040d212ccf94facf25a652`. The final serving commit includes only the documentation changes from [PR #81](https://github.com/chordsnstrings/trainer_what/pull/81); application, test and workflow files are identical. The first main run eventually finalized successfully after delayed status reporting. The documentation checkpoint then passed its own full main validation. No failed gate was waived.

Trainer **Today** prioritizes real urgent work, upcoming bookings, teaching and business actions, with a dedicated **Inbox** and phone client cards. The client hub keeps the selected client across messages, plans, nutrition, coaching context and membership. My Brain presents the next teaching/review action and an early private preview while preserving qualification gates. Subscriber **Today** keeps the current workout, resume or hold first, followed by optional dated WHOOP context, meal/log shortcuts and factual weekly progress. WHOOP connection, training permission, freshness and the actual server-confirmed adjustment remain distinct.

Nutrition now has five task groups, current-day selection, meal-scoped swaps and remaining-first groceries with recoverable purchased items. Music has compact persistent controls. Onboarding completion actions stay visible, Arabic controls use the selected locale and members see their coach’s identity. Joining preserves safe, expiring, coach-scoped offer intent through authentication/recovery; checkout uses current terms and correct prepaid totals/nonrenewal. Bookings lead with the schedule, cancellations require review, accepted writes survive read failures and support opens the accepted conversation. Phone Website Studio edits the existing versioned draft; preview/publication stay explicit and resizing preserves unsaved changes.

All nine original PR #79 gates and all eight original main jobs passed. PR #80 passed all eight [checks](https://github.com/chordsnstrings/trainer_what/actions/runs/39267441115); the final serving commit passed all eight [main jobs](https://github.com/chordsnstrings/trainer_what/actions/runs/39280780392). Final main application: **1,940 passed / 0 failed / 5 skipped**; PostgreSQL: **1,939 passed / 0 failed / 6 skipped**. Original conversation: **151 passed / 0 failed**, plus browser journeys. Actual browser navigation/save/reload, phone/desktop/Arabic layouts, WHOOP receipts, nutrition swaps, joining/commerce and editor behavior were verified; representative screenshots were inspected. Earlier failures were corrected and no gate was waived.

Coverage: [25 findings and 51 page/workflow reviews](docs/UX_WORKFLOWS_2026-10-19.md). Exact evidence: `docs/UX_WORKFLOWS_RELEASE_2026-10-19.json`. The 51 entries are a coverage map, not 51 new screens. No measured conversion/retention gain or physical-device acceptance is claimed. No migration or dependency was added; tests used isolated synthetic providers/accounts. Real WHOOP authorization remains the member’s action, separate from permitting recovery-based workouts. Music was already complete at 240 tracks/eight playlists; generation was not restarted.

The downloadable `trainsyou-ux-ui-audit-2026-10-19.html` was refreshed and saved as version 2 on 20 October 2026 after the workspace reconnected. It preserves all 25 findings, 51 page/workflow reviews and both fictional interactive concepts, adds a completion note to every finding and page, and links the verified application release. Original observations are labeled as historical context. All internal links and unique anchors validate, both unchanged scripts pass syntax checks, and the existing 24 state/control checks pass. These report checks do not claim a new browser rendering pass or a new application release. The earlier report remains in version history; no requested report work remains. This final documentation-only receipt records the verified serving commit above and follows normal automatic main checks separately; it makes no new application behavior claim. The UI request has no remaining implementation or deployment work.

### Music library complete — prior release

The existing music task is complete: 240 approved tracks across eight full playlists, delivered before this UX work. [PR #77](https://github.com/chordsnstrings/trainer_what/pull/77) fixed planning stalls. Failed or interrupted plans use standard arrangements without a new AI retry, with code-built explanations. Lifetime budgets were removed in PR #73; daily limits and reconciliation of uncertain paid intents remain enforced. This UX task keeps compact persistent workout controls and does not restart generation.

### WHOOP integration — live; members authorize their accounts

The recovery/training integration from [PR #71](https://github.com/chordsnstrings/trainer_what/pull/71) is already live. Trainer rules are in My Brain → Plans. Members connect in Connections and separately enable recovery-based workouts. Fresh scored recovery can make bounded reductions when a new workout starts; stale, unscored, revoked or unlinked readings do not automatically adjust training. Started sessions retain their prescription. Raw WHOOP readings remain outside model prompts. Real member account authorization and physical-device acceptance are distinct from isolated CI coverage.

### Continuing earlier work

Start with `AGENTS.md`, the current task above and `docs/PROJECT_MEMORY.md`. Feature documents under `docs/` retain detailed implementation contracts and release receipts. Earlier handoff history remains in [the pre-checkpoint Git snapshot](https://github.com/chordsnstrings/trainer_what/blob/b65051ae69798d7446a549eb7a22ef4eebc4683b/CLAUDE_HANDOFF.md). This shorter current handoff does not override earlier product decisions; it avoids republishing account/contact details and unrelated operational history.
