# Contextual Console v1.4.0 release and website integrity commissioning: 2026-12-15

Release, deployment and commissioning record. On 2026-12-15 the product owner explicitly authorised the steward, as one-off authority for this release only, to:

- merge the website integrity pull request;
- release and tag v1.4.0;
- deploy it to production;
- install the browser runtime on the production server;
- commission read-only website integrity monitoring of one housebuilder site in observation mode.

The authorisation does not change the authority model: merging feature work, tagging, releasing, deploying and enabling monitoring on a site remain HUMAN AUTHORITY, and switching a site to report mode was explicitly excluded. Client names, hostnames and site configuration are deliberately not recorded here; the reference site is a UK housebuilder website.

## Versions

| Product | Default branch head | Latest tag | Notes |
|---|---|---|---|
| Contextual Console | `8570d92` (`master`) | `v1.4.0` at `8570d92` | Previous release `v1.3.0` (2026-12-11) |

## What was released

- **Website integrity monitoring, disabled by default** (D-023, [issue #12](https://github.com/kwd-it/contextual-stewardship/issues/12)). [contextual-console #10](https://github.com/kwd-it/contextual-console/pull/10) was confirmed at its reviewed head `ebe85b5` with CI green on PHP 8.3 and 8.4 and a clean merge state. It was squash-merged as `237ecef`, with a tree identical to the reviewed head.
  - Each source opts in, and its configuration stays private.
  - Each configured development page is inspected in a sandboxed headless Chromium.
  - The rendered structured data starting price and postcode are compared with the visible page and with the plots feed.
  - Findings are verified before they are kept, and are baselined per check.
  - Coverage comes from full runs only.
  - A digest section is added only for sites in report mode.
- **Axios development dependency** moved off the versions with open advisories ([contextual-console #9](https://github.com/kwd-it/contextual-console/pull/9), `85464fc`); frontend build tooling only.
- **Release commit:** `chore(release): prepare v1.4.0` (`8570d92`), with the changelog section `[1.4.0] - 2026-12-15` and README and handover updates. Codex review: no material findings. The lightweight tag `v1.4.0` was pushed at `8570d92`; as for earlier releases, the tag is the publication and there is no GitHub Release object.

## Validation before tagging

- Pest suite 614 passed and 1 skipped on PHP 8.3 and on PHP 8.4.
- The no-mojibake check was clean.
- CI was green on `master` for `237ecef` and `8570d92`.

## Production deployment

The steward ran the deployment under the owner's authorisation, following the product repository's `docs/DEPLOYMENT.md` sequence:

1. **Before:** the production smoke test passed. The three daily schedules were listed. Both monitored sources had completed their 06:00 runs, and the row counts of the main tables were recorded.
2. **Backups**, taken in maintenance mode before any change:
   - a consistent local database copy, which passes the SQLite integrity check;
   - the previous `vendor` directory, previous commit (`8a9ed1d`) and `composer.lock`;
   - an off-site backup through the existing backup command.
3. **Deploy:**
   - fast-forward to `v1.4.0`;
   - `composer install --no-dev --optimize-autoloader`;
   - `migrate --force` (one migration, adding the website integrity tables, with a working `down()`);
   - `optimize:clear`, `route:cache` and `view:cache`, without `config:cache`.
4. **After:**
   - the smoke test passed again;
   - the schedules were unchanged;
   - the sign-in page answered;
   - the Website page redirected guests to sign-in;
   - every table count matched;
   - no new errors were logged;
   - the digest printed in its unchanged v1.3.0 form;
   - both sources ingested successfully when the scheduled-sources command was run once manually.
5. **Rollback readiness:** the previous commit, the `vendor` and database backups, and the migration's `down()`, with the feature switch off.

No source configuration, authentication, subscribers, schedules, backups or server access controls were changed by the deployment.

## Browser runtime

- **Capacity checked first:** Ubuntu 24.04, 1 vCPU, about 450 MB of RAM, 1 GB of swap and about 4 GB of free disk; unprivileged user namespaces are restricted by AppArmor.
- **Installed:**
  - Node.js 22 for the application user only, from the official archive with its published SHA-256 checked, and referenced by absolute path;
  - `playwright-core` 1.66.0 through `npm install --omit=dev`;
  - the matching Chromium headless shell.
- **Root changes:** the owner ran a reviewed root script that:
  - installed only the nine missing shared libraries, with no service restarts;
  - copied the browser into a root-owned directory that the application user cannot modify;
  - added an AppArmor profile that allows user namespaces for that exact binary only.

  The system-wide restriction stays on.
- **Sandbox verified:** the doctor passes under the application user. The browser's renderer and zygote processes were confirmed to run in their own user and PID namespaces, and no `--no-sandbox` flag was used. No host security protection was disabled.
- **Documentation follow-up:** the runtime notes learned here are documented in [contextual-console #11](https://github.com/kwd-it/contextual-console/pull/11). That pull request is documentation only.

## Commissioning, in observation mode

**Configuration.** The private configuration lives only on the server, outside any repository. It was prepared from the live pages, the site's tag manager container and the existing plots feed. It covers the eight published development pages:

- six selling developments, each mapped to its feed development;
- two coming-soon developments, expected to show no price.

Two feed developments have no published page and were not enrolled. No address roles or exceptions were configured, because nothing showed that the differing addresses are legitimate sales-office addresses.

**Tag manager behaviour.** It was observed without analytics pollution, consent manipulation or weakened browser restrictions:

- the container loads and injects the development structured data before any consent interaction, and the consent banner was never touched;
- analytics, advertising and conversion requests, and all non-GET requests, were blocked by the existing safeguards.

The site's separate structured pricing automation had gone live that day, and the rendered structured data now carried a starting price for every selling development.

**Activation sequence.**

1. Validate and store the configuration with the monitor disabled.
2. Turn on the global switch; the scheduled command reported no enabled monitors.
3. Run a forced single-development inspection.
4. Review the evidence.
5. Enable the monitor, still in observation mode.
6. Run a full inspection.

**Configuration adjustments from the evidence.**

- The first forced inspection was correctly recorded as incomplete (nothing concluded), because the page did not stop loading within the default 10-second settle timeout on this single-CPU server. The timeout was raised to 25 seconds in the server environment.
- The selectors were scoped to the page header.

**First full inspection.**

- All 8 pages rendered and settled, and 4 pages were rechecked.
- Checks: 38 passed, 4 failed and 4 inconclusive.
- Starting prices: in structured data and on the page, they matched the lowest available plot price for all six selling developments. The historical price discrepancies were no longer present.
- Postcodes: two developments still show a structured data postcode that differs from the postcode on the page. They are recorded as warnings for review.
- Missing entities: the two coming-soon developments have no structured data entity, so their price and postcode checks are inconclusive. This is recorded as a coverage gap, not as a mismatch.
- Baselines: established for all 42 conclusive checks.

**Resources.**

- A full run with rechecks took about 7.6 minutes, well inside the 15-minute ceiling. It ends long before the 06:30 digest.
- Peak proportional memory: browser about 220 MB, Node.js about 120 MB, PHP about 55 MB, about 290 MB combined. Swap absorbed the shortfall, with at least about 105 MB of memory still available.
- No out-of-memory kill occurred, and the web application kept answering during runs.
- This is adequate for one site; enrolling more sites or more pages should be re-measured first.

**Schedule and digest.**

- The 06:10 inspection is listed alongside the unchanged 06:00 ingest, 06:30 digest and 06:45 backup.
- The digest has no website section, because the site is in observation mode. No email was sent.
- The second monitored site is not enrolled, and plot monitoring of both sites is unchanged.

## Follow-up

- **2026-12-18:** review the first scheduled observation cycles (16, 17 and 18 December): completion and duration, memory, findings stability, and whether any finding was raised or resolved without a real change.
- **Report mode:** switching the site to report mode, and any address-role decision for the two postcode differences, remain owner decisions after that review.
- **Out of scope:** remediating the site's discrepancies was outside this task.
