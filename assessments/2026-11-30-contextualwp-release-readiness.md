# ContextualWP release readiness: 2026-11-30

Read-only assessment of what the next ContextualWP release would contain and what stands between it and a release. Verified against the repository and GitHub on 2026-11-30. The release itself (version bump, tag, publication and deployment) belongs to the product owner and has not been made.

## Why now

Anthropic retires `claude-sonnet-4-5` today (2026-11-30) and `claude-opus-4-5` on 2027-01-22. Retired models return a 404 error (Anthropic model deprecations page, checked 2026-11-30). From each ID's retirement date, any request a site sends with that saved ID fails (this affects sites with smart selection turned off; with it on, the default, Claude requests always use the current tier models). This continues until the site runs a release containing [contextualwp #13](https://github.com/kwd-it/contextualwp/pull/13) (D-020). The earlier target of 2027-01-30, set for the Mistral retirement of 2027-04-30 (issue #8), is therefore brought forward to as soon as #13 is merged.

## Unreleased changes

Last release: v1.3.7 (tag on 2026-10-14). `contextwp.php` and `composer.json` both read 1.3.7. Changes on `main` since then (head `ecfd772`, CI green on PHP 8.3 and 8.4), plus one open pull request:

| Change | Kind | Status |
|---|---|---|
| Static PHPUnit data providers ([#9](https://github.com/kwd-it/contextualwp/pull/9)) | Tests only | Merged |
| Stale provider-switch comment removed (`f4d19ab`) | Comment only | Merged |
| Mistral mini and large tiers moved to `mistral-large-4`, with chunk-aware parsing and `reasoning_effort: "low"` ([#11](https://github.com/kwd-it/contextualwp/pull/11), D-019) | Runtime | Merged; **live Mistral test outstanding** |
| `claude-opus-4-5` recorded as retiring on 2027-01-22 ([#12](https://github.com/kwd-it/contextualwp/pull/12)) | Catalogue and docs | Merged |
| Retired Claude IDs sent to their same-family successors ([#13](https://github.com/kwd-it/contextualwp/pull/13), D-020) | Runtime | Open; Codex review found no material findings; CI green; awaiting owner merge |

`docs/CHANGELOG.md` `[Unreleased]` records every runtime change above. None alters an endpoint, response shape or documented hook, so the release classifies as a **patch** under the plugin's `docs/COMPATIBILITY.md` (v1.3.8 if nothing else lands). This matches v1.3.6 and v1.3.7, which shipped model-currency fixes as patches.

## Release readiness

- **Automated checks:** the full PHPUnit suite passes on PHP 8.3 and 8.4 on `main` and on the #13 branch (150 tests with #13; 9 skips existed before). There is nothing to fix within the steward's authority.
- **Housebuilder Pack and Console:** no interface used by either changes, so no coordinated release is needed (`ecosystem/compatibility.md`).

## Owner actions before release (human-only)

1. Merge [contextualwp #13](https://github.com/kwd-it/contextualwp/pull/13).
2. **Live Mistral test** (outstanding since #11, needs the owner's Mistral API key and a site configured for Mistral). Run one editor chat on a short prompt and one on a long prompt with `mistral-large-4`. Confirm that a text answer comes back, that no reasoning text is shown, and that latency stays within the 30-second timeout.
3. **Live Claude test** (needs the owner's Anthropic API key). On a site with `claude-sonnet-4-5` saved, run one editor chat and confirm that an answer comes back and the response reports `claude-sonnet-4-6`.
4. Approve and make the release (version bump, changelog heading, tag on `main`), then deploy to sites by hand.
5. Sites with smart selection off and a deprecated Mistral model saved still need to select a current model before 2027-04-30 (issue #8). Claude needs no equivalent step after #13.

## Update later on 2026-11-30

- The owner approved merging #13 and publishing v1.3.8, on condition that release validation succeeds. #13 was merged at its reviewed head as `8a1a58f`, and CI is green on `main`.
- All changes since v1.3.7 were revalidated on `main`: PHPUnit passes on PHP 8.3 and 8.4 (150 tests; the skips and deprecations existed before), `php -l` passes on every changed PHP file, and `composer validate` passes. No material release-readiness issue was found.
- The release commit is prepared in [contextualwp #14](https://github.com/kwd-it/contextualwp/pull/14) (Codex review: no material findings). It is neither merged nor tagged.
- **Blocked:** the live Mistral and Claude tests could not be run. The session had no authorised API key and no test WordPress site, and enumerating the password manager was refused by the session's permission controls. Under the owner's condition, v1.3.8 is not published until these tests pass. The owner can run them, or provide a test site or key access for the steward, as described under "Owner actions before release" above (steps 2 and 3).

## Released: v1.3.8 (2026-11-30)

- **Credentials:** no Anthropic or Mistral API credential exists in the owner's password manager. The owner then recorded D-021: ContextualWP is internal, the Anthropic and Mistral integrations are unused, and the owner accepts releasing without live validation of them. **Their live API compatibility in v1.3.8 is unverified**; they are covered by the PHPUnit regression suite only (`ClaudeProviderTest`, `ClaudeRetiredModelTest`, `MistralProviderTest`, `ModelCatalogTest`).
- **OpenAI live validation:** passed on 2026-11-30. The test ran through the real `/contextualwp/v1/generate_context` endpoint on a throwaway local WordPress 7.1.5 site (SQLite) with the release candidate `0a1491a` active, using an existing OpenAI key the owner chose. All three requests returned HTTP 200 with a text answer grounded in the test post, in under 5.1 seconds:
  - Saved `gpt-5.5` with smart selection off: sent `gpt-5.5`.
  - Smart selection, short prompt: sent `gpt-6-luna`, with 0 reasoning tokens, so `reasoning.effort: none` took effect.
  - Smart selection, long prompt: sent `gpt-5.4-mini`.
  - The large tier is the same `gpt-5.5` already tested directly.
  - The steward-owned smoke-test OpenAI key was rejected by OpenAI as invalid and needs replacing.
- **Release:** [contextualwp #14](https://github.com/kwd-it/contextualwp/pull/14) was merged at its reviewed head with CI green, as `d9feff3`. Tag `v1.3.8` was pushed on `main` at `d9feff3`. The test site was removed, and no key was written to disk or logged.
- **Not done (outside scope):** deploying to individual websites.
