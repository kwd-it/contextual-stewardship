# Contextual Console v1.3.0 release: 2026-12-11

Release and deployment record. The product owner explicitly authorised the steward to release, tag and deploy this version, for this release only (2026-12-11). The authorisation does not change the authority model: tagging, releasing and deploying remain HUMAN AUTHORITY.

## Versions

| Product | Default branch head | Latest tag | Notes |
|---|---|---|---|
| Contextual Console | `8a9ed1d` (`master`) | `v1.3.0` at `8a9ed1d` | Previous release `v1.2.1` (2026-06-25) |

## What was released

- **Daily monitoring email redesigned as a severity-led digest** ([contextual-console #8](https://github.com/kwd-it/contextual-console/pull/8), merged at its reviewed head with CI green as `f72eb33`). The subject reflects the highest severity across all monitored sites. The site comparison is ordered by operational priority. Errors and warnings are grouped, with investigation links. Routine information and dataset changes are summarised.
- **Missing coverage and recovery are visible.** A scheduled source (one with `endpoint_url`) with no run in the period is reported as an error. A source added during the period is reported as awaiting its first run. A failure that a later run recovered from is reported as recovered, not as a current failure. Issue detection, acknowledgement, supersession and recovery rules are unchanged.
- **Maintenance since v1.2.1:**
  - the Symfony 7.4 LTS lock fix for the PHP 8.3 minimum;
  - the dependency lock refresh (Laravel 13.4.0 -> 13.39.0, every package within its existing major);
  - the `composer.json` package metadata;
  - the GitHub Actions test workflow;
  - neutralised documentation and test fixtures.
- **Release commit:** `chore(release): prepare v1.3.0`, with the changelog section `[1.3.0] - 2026-12-11` and README and handover updates. Codex review: no material findings.

## Validation

- **Before tagging:** Pest suite 467 tests passed on PHP 8.3 and 8.4; CI green on `master`.
- **Production deployment:** run by the steward under the owner's authorisation, following the product repository's `docs/DEPLOYMENT.md` checklist. The steps were:
  - maintenance mode;
  - a consistent local database copy and an off-site backup through the existing backup command;
  - `composer install --no-dev --optimize-autoloader`;
  - `migrate --force` (nothing to migrate);
  - `optimize:clear`, `route:cache` and `view:cache`, without `config:cache`.

  No environment values, credentials, source configuration or schedules were changed, and no server access controls were altered.
- **Post-deployment checks:**
  - the production smoke test passed every check before and after the deployment;
  - the scheduler still lists the three daily commands;
  - the sign-in page answers;
  - every production monitored source ingested successfully when the scheduled-sources command was run once manually;
  - no new errors were logged.
- **Personal test digest:** one Profile test email was sent to the owner's own login address. No subscriber distribution was triggered. The generated digest's subject, severity classification and site ordering matched the underlying production data, and every link resolved to the matching Console page. A server-side render of the same report matched the approved design at desktop and mobile widths. Actual mail-client rendering could not be checked by the steward, because the recipient mailbox is not available in the steward's browser; the owner confirms receipt and rendering.

## Follow-up (not part of this release)

- **Dependabot alerts:** open alerts on the Console's npm development dependency `axios` (frontend build tooling, not part of the PHP application served in production) were reported when the release was pushed. Address them in a separate maintenance change, not as part of this deployment.
