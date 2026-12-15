# Contextual Console v1.4.0 release and website integrity commissioning: 2026-12-15

Release, deployment and commissioning record. On 2026-12-15 the product owner explicitly authorised the steward, as one-off authority for this release only, to:

- merge the website integrity pull request;
- release and tag v1.4.0;
- deploy it to production;
- install the browser runtime on the production server;
- commission read-only website integrity monitoring of one housebuilder site in observation mode.

The authorisation does not change the authority model: merging feature work, tagging, releasing, deploying and enabling monitoring on a site remain HUMAN AUTHORITY, and switching a site to report mode was explicitly excluded. Client names, hostnames, server details and site configuration are deliberately not recorded here; the reference site is a UK housebuilder website.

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

1. **Before:** the production smoke test passed. The three daily schedules were listed. Both monitored sources had completed their scheduled runs, and the row counts of the main tables were recorded.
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

- Server capacity and compatibility were checked before installation.
- The runtime was installed as `docs/WEBSITE-INTEGRITY.md` describes. Node.js and `playwright-core` 1.66.0 are installed for the application user only, and the Node.js archive was checked against its published checksum. The owner ran a reviewed root script for the few steps that need root; it did not restart any service.
- **Sandbox verified:** the doctor passes under the application user. The browser's renderer processes run in their own namespaces, and no `--no-sandbox` flag was used. No host security protection was disabled or weakened.
- The generic runtime lessons are documented in [contextual-console #11](https://github.com/kwd-it/contextual-console/pull/11), a documentation-only pull request.

## Commissioning, in observation mode

- **Private configuration:** the site's configuration was prepared from the live site and the existing plots feed. It is kept only on the server, outside any repository.
- **Activation sequence**, as documented:
  1. Validate and store the configuration with the monitor disabled.
  2. Turn on the global switch.
  3. Run a forced single-page inspection.
  4. Review the evidence.
  5. Enable the monitor in observation mode.
  6. Run a full inspection.

  The first forced inspection was correctly recorded as incomplete, and nothing was concluded from it. A server timing setting was adjusted, as the documentation now describes, and later inspections completed.
- **Script-added structured data:** the structured data the site adds with scripts was observed without analytics pollution, consent manipulation or weakened browser restrictions.
- **First full inspection:** every configured page rendered.
  - 46 checks: 38 passed, 4 failed and 4 inconclusive.
  - All starting price checks passed.
  - Two postcode differences between structured data and the page are recorded as warnings for review.
  - Two pages without a structured data entity are recorded as coverage gaps rather than mismatches.
  - Baselines were established for the 42 conclusive checks.
- **Resources:**
  - a full run took under 8 minutes, inside the 15-minute ceiling and well before the digest;
  - the combined peak memory was about 300 MB;
  - no out-of-memory kill occurred, and the web application kept answering during runs;
  - this is adequate for one site, and enrolling more should be re-measured first.
- **Schedule and digest:**
  - the inspection is scheduled at its documented default time, after the ingest and before the digest, and the existing ingest, digest and backup schedules are unchanged;
  - the digest has no website section while the site is in observation mode, and no email was sent;
  - the other monitored site is not enrolled, and plot monitoring of both sites is unchanged.

## Follow-up

- **2026-12-18:** review the first scheduled observation cycles (16, 17 and 18 December): completion and duration, memory, findings stability, and whether any finding was raised or resolved without a real change.
- **Report mode:** switching the site to report mode, and any address-role decision for the two postcode differences, remain owner decisions after that review.
- **Out of scope:** remediating the site's discrepancies was outside this task.
