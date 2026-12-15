# Cross-project interfaces and compatibility

Verified against the repositories on 2026-10-10. Update this file in the same cycle as any release or interface change.

## Version matrix

| Consumer | Requires | Declared where | Enforced how |
|---|---|---|---|
| Housebuilder Pack 0.4.9 (released 2026-11-26, annotated tag `v0.4.9` (tag object b5e9a84) at commit f883200; verified on GitHub 2026-11-30, commit re-checked 2026-12-14) | ContextualWP core >= 1.3.3 | `CONTEXTUALWP_HOUSEBUILDER_PACK_MIN_CONTEXTUALWP_VERSION`, `requires_contextualwp` in registration, README | Pack checks `CONTEXTUALWP_VERSION` and shows an admin notice; core marks the pack "Incompatible" in admin. Neither blocks activation. If `CONTEXTUALWP_VERSION` is undefined the Pack treats core as compatible. |
| Housebuilder Pack 0.4.9 | WordPress >= 6.4, PHP >= 8.3; header says tested up to WordPress 6.8. Regression-tested on WordPress 7.2 on 2026-12-14 with no incompatibility ([2026-12-14 regression record](../assessments/2026-12-14-wordpress-7-2-regression-and-console-axios.md)); the header refresh to `Tested up to: 7.2` ([pull request #8](https://github.com/kwd-it/contextualwp-housebuilder-pack/pull/8)) was merged to `main` as b8affd2 on 2026-12-14 on the owner's authorisation and is unreleased, so 0.4.9 as installed still says 6.8; the 6.4 minimum is unchanged (D-022). 0.4.9 is the first release with the PHP 8.3 minimum ([pull request #1](https://github.com/kwd-it/contextualwp-housebuilder-pack/pull/1), D-009); 0.4.8 (2026-06-25) declared PHP >= 8.1 | Plugin header, `composer.json` | WordPress enforces the header minimums. No `Requires Plugins` header. |
| ContextualWP 1.3.8 (released 2026-11-30, tag `v1.3.8` at d9feff3; verified on GitHub 2026-11-30) | PHP >= 8.3 since 1.3.6 (released 2026-10-10, D-009); 1.3.5 and earlier declared PHP >= 8.1 | `composer.json` and the `Requires PHP: 8.3` plugin header | WordPress enforces `Requires PHP`, so it does not offer 1.3.6 or later to sites on older PHP. **No WordPress minimum is declared anywhere**, deliberately: declaring `Requires at least` and `Tested up to` (F-5(b)) was deferred by the owner on 2026-12-14 (D-022). Regression-tested on WordPress 7.2 on 2026-12-14 with no incompatibility ([2026-12-14 regression record](../assessments/2026-12-14-wordpress-7-2-regression-and-console-axios.md)). |
| Contextual Console 1.4.0 (released 2026-12-15, tag `v1.4.0` at 8570d92; verified on GitHub 2026-12-15) | Housebuilder Pack >= 0.4.6 for asset-completeness fields | README, `CHANGELOG.md`, handover doc | **Not enforced in code.** Missing fields are treated as `unknown` and are non-actionable. No ContextualWP core requirement is stated. |
| Contextual Console 1.4.0 | PHP ^8.3, Laravel ^13.0 (lock: 13.39.0, Symfony 7.4.22 LTS) | `composer.json`, `composer.lock` | Composer. The 1.2.1 lock resolved Symfony 8.0 packages that required PHP >= 8.4; this was fixed by [pull request #2](https://github.com/kwd-it/contextual-console/pull/2) (owner decision, 2026-10-10: the lock resolves Symfony 7.4 LTS and `config.platform.php` pins resolution to 8.3.0) and released in 1.3.0, so the declared and effective minimums now agree. The PHP lock is unchanged since 1.3.0. The suite passes under PHP 8.3 and 8.4 locally and in CI (verified 2026-12-15). 1.4.0 also moves the frontend-only axios devDependency from `>=1.11.0 <=1.14.0` to `^1.20.0` ([pull request #9](https://github.com/kwd-it/contextual-console/pull/9)). |
| Contextual Console 1.4.0 website integrity monitoring (optional, disabled by default) | Node.js >= 20, `playwright-core` 1.66.0 (exact pin, no dependencies of its own) and the matching Chromium headless shell; a host that lets that binary create user namespaces for its sandbox | `package.json`, `docs/WEBSITE-INTEGRITY.md` | Only when `WEBSITE_INTEGRITY_ENABLED=true`. The `website-integrity:doctor` command checks the Node version, the installed `playwright-core` and a sandboxed browser launch; a launch that cannot sandbox fails rather than running unsandboxed. Installed on production on 2026-12-15 ([release record](../assessments/2026-12-15-console-v1-4-0-release.md)). |

Maximum versions are declared nowhere. A core major release would not be detected by the Pack or the Console.

## Interface 1: ContextualWP sector pack contract (core <-> Pack)

Documented in core's `docs/PACK-SPEC.md`; implemented in `includes/SectorPacks/`.

- Registration: `contextualwp_register_sector_pack( array $meta ): bool` during the `contextualwp_sector_packs_init` action (fired on `plugins_loaded` priority 20). Required keys `slug`, `name`, `version`; optional `description`, `author`, `requires_contextualwp` (minimum only), `settings_url`.
- Core filters the Pack hooks: `contextualwp_manifest_schema_relationships`, `contextualwp_schema`, `contextualwp_manifest_schema`, `contextualwp_schema_interpretation`, `contextualwp_acf_schema_field_groups`.
- Convention: a pack adds its own top-level key to `interpretation` (the Pack uses `housebuilder_pack`) and never overwrites `interpretation.contextualwp`.
- Packs must not depend on core internals beyond documented hooks, and core must behave identically with no packs active.

Compatibility risk: any change to these hook names, their argument shapes, the registration keys or the `plugins_loaded` timing affects the Pack.

## Interface 2: Housebuilder plots feed (Pack -> Console)

`GET /wp-json/contextualwp-housebuilder/v1/plots`, capability `edit_posts` by default (filter `contextualwp_housebuilder_rest_plots_capability`), published plot-like posts only. Query: `page`, `per_page` (default and maximum 500), legacy `limit`. Since Pack 0.4.9 (2026-11-26) results are ordered by modification date then post ID, both descending, so pagination is stable when plots share a modification time; fields, limits and permissions are unchanged.

Row fields and how the Console uses them:

| Field | Console use |
|---|---|
| `id` | Required, must be unique per source; drives change detection |
| `status` | Expected values `available`, `coming_soon`, `reserved`, `sold`; other values raise `invalid_value` |
| `price` | Required when status is `available`; numeric, >= 0 |
| `development`, `url` | Development label, with URL fallback |
| `last_modified_by` | Display only (display name, never user identifiers) |
| `has_floor_plan`, `floor_plan_required`, `floor_plan_completeness_status` | Warning raised only when `floor_plan_required === true` and status is `missing` |
| `has_intro_video`, `has_intro_image`, `intro_media_type`, `intro_media_completeness_status` | Stored, not raised as issues since Console 1.2.1 |
| `title`, `bedrooms`, `house_type`, `last_updated`, `wp_id` | Stored and displayed |

Completeness status enum: `present`, `missing`, `unknown`. `unknown` is never actionable.

Website integrity monitoring (Console 1.4.0, released 2026-12-15, [pull request #10](https://github.com/kwd-it/contextual-console/pull/10); D-023) also reads `status`, `price`, `development` or `url`, and `last_updated` from stored snapshots to calculate a development's starting price (the lowest price among plots whose status is configured as eligible, by default `available`) and to recognise recent changes that may not be published yet. It treats a stale or failed ingest, a page count that may be truncated by pagination, duplicate IDs with different values, unrecognised statuses and missing prices as inconclusive rather than as a mismatch, so a change to the status vocabulary, price semantics or `last_updated` now also affects those comparisons. It reads nothing else from the Pack; the development pages and their schema.org structured data are read from the public site, not through any ContextualWP or Pack interface.

Verified end to end on WordPress 7.2 on 2026-12-14: Pack 0.4.9 served the feed to a Console ingest from `master` at 85464fc with the documented fields, enum, pagination and permission, and the rows matched a WordPress 6.8.13 control exactly ([2026-12-14 regression record](../assessments/2026-12-14-wordpress-7-2-regression-and-console-axios.md)). Known defect: a plot linked to a non-published house type reports that house type's post ID as `house_type` instead of `null` (F-16).

Compatibility risk: the status vocabulary and the completeness enum are defined independently in each repository. Renaming a field, changing an enum value, or changing pagination defaults affects the Console's ingest, issue detection and daily summaries.

## Interface 3: ContextualWP core endpoints (core -> Console and other tools)

The Console can also ingest core's `GET /wp-json/mcp/v1/list_contexts` through its `contextualwp_list_contexts` adapter (maps `post_id`/`ID`/`context_id` to `id`, `acf.price` to `price`, `plot_status`/`availability` to `status`), with `http_json_items_key` to unwrap a wrapped list and `page`/`per_page` pagination. This path is documented but the primary production path is Interface 2.

Core routes and permissions as of 1.3.8 (unchanged since 1.3.5):

| Route | Method | Permission |
|---|---|---|
| `mcp/v1/manifest` | GET | public, rate limited |
| `mcp/v1/list_contexts` | GET | `read` capability |
| `mcp/v1/get_context` | GET | logged in, or public when the post is public |
| `mcp/v1/site_diagnostics` | GET | `manage_options`, rate limited |
| `contextualwp/v1/schema` | GET | `manage_options` |
| `contextualwp/v1/acf_schema` | GET | `edit_posts` |
| `contextualwp/v1/generate_context` | POST | `edit_posts` |

Authentication from the Console is WordPress Application Passwords over HTTP Basic, with the header value supplied from an environment variable named per source.

## Interface 4: Console ingest configuration (operator -> Console)

Per-source settings stored in the Console database: `endpoint_url`, `auth_header_name`, `auth_token_env_key`, `http_json_items_key`, `http_plot_payload_adapter`, `http_pagination_mode`, `http_page_param`, `http_per_page_param`, `http_per_page`. There is no admin UI for these; they are set with a database client or `tinker`. Renaming any of them, or the environment variable a production source names, is a production-affecting change.

## Release coupling

When a change spans interfaces, release producer first in an additive way, then the consumer, then (if ever) remove the old shape. Record the order in the proposal and update the matrix above on each release.
