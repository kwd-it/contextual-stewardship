# WordPress 7.2 regression and Console axios merge: 2026-12-14

Outcome record for the two owner decisions in [issue #6](https://github.com/kwd-it/contextual-stewardship/issues/6), from a session the product owner started by hand on 2026-12-14. On that date the owner approved both items, scoped as follows:

- **Merge [contextual-console #9](https://github.com/kwd-it/contextual-console/pull/9).** No release, version bump or deployment.
- **Approve [proposal #10](https://github.com/kwd-it/contextual-stewardship/issues/10), F-5(a).** Regression-test both plugins on a disposable, non-client WordPress 7.2 site with PHP 8.3 and synthetic fixtures, then refresh the Housebuilder Pack's `Tested up to`.
- **Defer F-5(b)**, WordPress headers for ContextualWP itself, and keep the Pack's minimum WordPress version unchanged (D-022).

No client website, production or staging system was touched, and no plugin was released.

## 1. Contextual Console #9: axios constraint merged

- **Before merging**, every condition was re-checked:
  - the head was still the reviewed commit `cd7d312`, a single commit touching only `package.json` and `CHANGELOG.md`;
  - the base was current `master` (`8a9ed1d`);
  - both CI checks (Pest on PHP 8.3 and 8.4) had passed;
  - the merge state was `clean`, the pull request was not a draft, and no review requested changes.
- **Merge:** under the owner's explicit authorisation, using the repository's rebase convention with the head SHA pinned. The result is `85464fc` on `master` (2026-12-14T14:22:10Z). The local checkout was fast-forwarded and is clean.
- **After merging:**
  - CI on `master` at `85464fc` passed.
  - A clean build of the merged tree resolved axios 1.22.0, and `npm run build` passed. `npm audit` reported 0 vulnerabilities; no npm lock file is committed, so this is the resolution at install time.
- **Not done:** no release, `CHANGELOG.md` version heading, tag or deployment. The change sits under `[Unreleased]` and reaches production with the next Console deployment, which is the owner's.
- **Task branch:** `chore/axios-advisory-floor` is retained until then, per `governance/development-workflow.md`.
- **Dependabot:** at 14:46 UTC, 24 minutes after the merge, the 20 open alerts (all npm `axios`, all on `package.json`) had not yet been re-evaluated, and 8 older alerts remained auto-dismissed. Every open alert's vulnerable range ends below 1.20.0 (first patched versions 1.15.0 to 1.20.0), so none intersects the merged `^1.20.0` constraint. They are expected to close automatically when GitHub reprocesses the manifest. The next stewardship cycle confirms this, and if any alert remains open it is investigated there.

## 2. WordPress 7.2 regression (F-5(a), proposal #10)

### Environment

A disposable site was built in a temporary directory on the owner's machine and deleted afterwards:

- **WordPress 7.2**: the release zip, checksum verified against wordpress.org; wordpress.org reported 7.2 as the current stable release on 2026-12-14.
- **Runtime:** PHP 8.3.13, and a private MySQL 5.7.33 instance with its own data directory on a non-standard local port.
- **Plugins:** ACF 6.8.13 (wordpress.org, "tested up to 7.2"), ContextualWP 1.3.8 (`git archive` of tag `v1.3.8`), and the Housebuilder Pack 0.4.9 (`git archive` of tag `v0.4.9`, built like a release with `composer install --no-dev`).
- **Synthetic fixtures only:** invented development, plot and house-type post types; ACF local field groups covering every field type in ContextualWP's `docs/QA.md` except the repeater (ACF Pro only); three developments (one draft) and four house types (one draft); and 30 plots. The plots include a draft, a block-stored floor plan, a status outside the Console vocabulary, a plot with no data, and 20 plots sharing one modification time to test pagination.
- **No outbound traffic:** an mu-plugin answered OpenAI requests with a canned reply and blocked every other outbound HTTP request, so no live AI provider was called and no credential was used.
- **WordPress 6.8.13 control site:** identical plugins and fixtures. It was used to separate WordPress 7.2 changes from existing behaviour.

### Results

| Baseline area | Source of the check | WordPress 7.2 result |
|---|---|---|
| Pack activation and notices, core active and inactive | Pack `DEVNOTES.md` testing workflow | Pass. No fatal. With core inactive, the core-missing notice shows to administrators only and the plots route is absent. No notices with core active. |
| Pack bootstrap cases 1 to 3 | Pack `DEVNOTES.md` | Pass. A built install and a Composer-managed install register as compatible with no notice. With classes missing, the single "could not load" warning shows to administrators only and the front end still serves. |
| Baseline vs with-pack exports (manifest, schema, acf_schema) | Pack `README.md` / `DEVNOTES.md` comparison loop | Additive. The one replaced value is core's `interpretation.contextualwp.relationships`, which switches from ACF fallback edges to the pack's manifest edges, as core's README documents. |
| WordPress 6.8.13 vs 7.2 exports, with the pack active | Control comparison | Identical apart from site URL, name and WordPress version. |
| Core endpoint stability and permissions (all 7 routes, anonymous to administrator) | ContextualWP `docs/QA.md` "Core QA", README | Pass. Every route answers as documented and as listed in `ecosystem/compatibility.md` Interface 3. Error behaviour is as designed: invalid post type 400, malformed ID 400, missing post 404 when signed in and 403 when anonymous. |
| Caching behaviour | `docs/QA.md`, README "Caching" | Pass within a request. `/schema` and `/acf_schema` serve cached results within the TTL and regenerate after a flush. Across requests nothing persists without a persistent object cache, as before (see F-10 below). |
| No schema leakage | `docs/QA.md` | Pass. `acf_schema` exposes no field keys, group keys or paths; `site_diagnostics` exposes no secrets; the API key never appears in a response or log. |
| Sector pack registry screen | `docs/QA.md` | Pass. The pack is listed as Compatible, and the empty state is shown when none is registered. |
| AskAI and admin chat (C1 page, C2 multi, C3 CPT; field helper prompts) | `docs/QA.md` sections 1 and 2 | WordPress-side pass with a stubbed provider. Every context type assembles and sends a Responses API request (with bearer authorisation, the fixture context in the payload and smart model selection unchanged) and renders the reply. In the editor, AskAI icons appear on all 23 ACF fields tested, including group subfields, and the tooltip anchors to its field inside the viewport. The chat modal stays in the viewport, Media Library chat is disabled with its notice, and neither plugin produces browser errors. Live answer quality was not re-rated: it does not depend on the WordPress version, and D-021 limits live checks to releases. |
| Plots feed contract | Interface 2 below, Pack README | Pass. Authentication is 401 anonymous, 403 for a subscriber and 200 for `edit_posts`. Checked: the exact documented field set; enum values; floor-plan and intro-media signals, including block-stored floor plans; draft plot exclusion; draft development title; `limit` and `per_page` precedence; stable ordering. Paging with `per_page=7` across tied modification times returned all 29 plots exactly once. All 29 rows were identical to the 6.8.13 control. |
| Console ingest | Console `master` at `85464fc`, PHP 8.4.20, disposable SQLite copy, its own `.env` | Pass. The HTTP source paged the feed and stored 29 unique plots. The first run raised exactly the expected warnings: a missing status, an invalid status and two required floor plans missing. The second run reported `changed=1` for a price edit and dropped a floor-plan warning once the floor plan was added. |
| PHP errors | Debug logs on both sites | Nothing from either plugin or ACF except F-17. |

**Conclusion:** no WordPress 7.2 incompatibility in ContextualWP 1.3.8 or the Housebuilder Pack 0.4.9.

Two observations about WordPress 7.2 itself, neither of which needs plugin changes:

- The block editor places classic meta boxes, and so ACF fields and their AskAI icons, in a collapsible "Meta Boxes" pane below the content. Editors may need to expand it.
- WordPress 7.2 registers a `wp-abilities/v1` REST namespace; nothing in the ecosystem collides with it.

### Outcome

- **Housebuilder Pack:** [pull request #8](https://github.com/kwd-it/contextualwp-housebuilder-pack/pull/8) changes four files:
  - the header `Tested up to` moves from 6.8 to 7.2;
  - README and the `CLAUDE.md` platform line state the same value;
  - a changelog entry is added under `Unreleased`.

  `Requires at least: 6.4`, `Requires PHP`, the version and the constants are unchanged. `composer test` passes (83 tests, 177 assertions, PHP 8.3), and the Codex review found no material findings. The merge was the owner's, because the change touches the plugin header and an instruction file and so falls outside D-016. **Update, later on 2026-12-14:** the owner authorised the merge. After re-checking the reviewed head `e87220d`, both PHPUnit checks and a clean merge state, the steward merged it by rebase with the SHA pinned, as `b8affd2` on `main`. No version bump, tag or release was made, so the new value is published by the next Pack release.
- **ContextualWP:** no change. Its no-WordPress-headers policy stands (D-022).
- **`ecosystem/compatibility.md`:** updated in the same change as this record.

### Coverage limits

- The ACF repeater and flexible content fields were not exercised, because they need ACF Pro, which is not available as a free download.
- The Pack's "real local site" check used synthetic content, not a copy of any client site, as the fixture policy requires.
- Live AI provider output was not exercised (see the AskAI and chat row above).

## New findings (pre-existing, not WordPress 7.2 incompatibilities)

Both were reproduced identically on the WordPress 6.8.13 control. They are recorded here and deliberately not fixed in the approved scope.

### F-16. Plots feed returns a linked house type's post ID when that house type is not published

- **Verified:** `PlotDatasetMapper::linkedPostTitle()` in the Pack falls back to returning the raw reference when it is a string. Real WordPress returns post meta as strings: an ACF post-object field stores `"14"`, for example. So a plot linked to a draft, private or deleted house type reports `house_type: "14"` instead of `null`. The Pack README documents house type titles as publish-only. The unit test `PlotDatasetMapperDevelopmentTest` asserts `null`, but stubs the meta as an integer, so it never reaches the fallback.
- **Effect:** the Console stores and displays the number as the house type. No issue is raised and nothing breaks.
- **Classification:** AUTONOMOUS. It is an obvious defect against documented behaviour, the fix is local (treat a numeric string that resolves to a non-published post as unresolved, and add a test with string meta), and it is additive for the Console. Candidate for a future cycle.

### F-17. The Pack translates its registration strings before `init`

- **Verified:** `PackRegistrar::buildRegistrationConfig()` calls `__()` during `plugins_loaded`. WordPress 6.7.0 and later then log a `_load_textdomain_just_in_time` notice on every request when `WP_DEBUG` is on.
- **Effect:** debug log noise only; the Pack ships no translations.
- **Classification:** AUTONOMOUS, low priority. Defer the translation, or register untranslated metadata and translate at display.

### F-10, reconfirmed

The rate limit on the public manifest is not enforced across requests without a persistent object cache: 65 consecutive HTTP requests received no 429. The limiter itself works within a request, returning 429 at the 61st call. The same per-request-only caching applies to `/generate_context` responses. Unchanged since 2026-10-10.

## Boundaries observed

- **Merges:** the only merge was the owner-authorised contextual-console #9. The Pack pull request awaits the owner.
- **Not done:** no version bump, tag, release or deployment; no change to ContextualWP; no client site, production or staging system touched.
- **Data and credentials:** no client data used, no live provider key used, nothing confidential recorded.
- **Clean-up:** the disposable sites, the MySQL instance, the Console copy and all fixtures were deleted at the end of the session.
