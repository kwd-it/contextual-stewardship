# Stewardship cycle 8 outcome: 2026-11-30

Combined assessment and outcome record for the eighth stewardship cycle, fired by the weekly schedule with no run-specific payload. External facts were verified on 2026-11-30 against the sources named; repository facts by reading the repositories and running every test suite in the Routine's cloud environment. The [initial assessment](2026-10-10-initial-assessment.md) remains the reference for findings not restated here.

## Capability gates

Both gates in `governance/routine.md` held: `tooling/codex/setup.sh` exited 0 in this run, and the recorded cloud verification of 2026-10-11 stands. The run operated in AUTONOMOUS-to-PR mode.

## Schedule gap since cycle 7

Cycle 7 ran on 2026-11-09. No cycle record, task branch, pull request, issue or commit dated 2026-11-16 or 2026-11-23 exists in any of the four repositories. Whether the two intervening scheduled Mondays fired at all cannot be determined from the repositories, and this run cannot see the Routine's own schedule state; if the owner did not pause or skip those cycles deliberately, the Routine's schedule configuration is worth checking in the Claude UI. Nothing in the ecosystem shows harm from the gap: this cycle covers the three weeks.

## Versions at time of assessment

| Product | Default branch head | Latest tag | Last commit | Tests (PHP 8.3, this run) |
|---|---|---|---|---|
| ContextualWP | `main` @ dc102a3 | v1.3.7 | 2026-11-02 | 133 tests, 335 assertions, pass (9 skips, as expected with the stub bootstrap) |
| Housebuilder Pack | `main` @ f883200 | v0.4.9 | 2026-11-26 | 83 tests, 177 assertions, pass |
| Contextual Console | `master` @ f270be4 | v1.2.1 | 2026-11-02 | 444 tests, 2124 assertions, pass |

No open pull requests existed in any product repository at the start of the run; no `Merge: automatic` pull requests from earlier runs remained to re-evaluate. CI is green on every default branch head that has CI (both plugins).

## Summary

Two material changes in three weeks: the product owner released Housebuilder Pack v0.4.9 (2026-11-26), whose plots-feed pagination fix and newly released PHP 8.3 minimum are now reflected in `ecosystem/compatibility.md`; and Anthropic deprecated `claude-opus-4-5` (2026-11-23, retirement 2027-01-22), which this run acted on with one autonomous ContextualWP pull request awaiting owner merge. Everything else is healthy and current.

## Changes since cycle 7

- **Housebuilder Pack v0.4.9** released by the product owner on 2026-11-26 (tag `v0.4.9` at b5e9a84): the plots feed now orders results by modification date then post ID, both descending, so pagination is stable when plots share a modification time (common after a bulk import). Fields, the completeness enum, pagination limits and permissions are unchanged, so the Console needs no change; its ingest keys on plot `id`, not order. This is also the first release carrying the PHP 8.3 minimum from D-009 (0.4.8, 2026-06-25, declared PHP >= 8.1). `ecosystem/compatibility.md` updated in this cycle (version matrix and Interface 2).
- No other commits, tags, releases, issues or pull requests in any product repository since cycle 7.

## Currency verification (2026-11-30)

- **Anthropic** (platform.claude.com/docs/en/about-claude/model-deprecations): `claude-opus-4-5-20251101` (including the undated `claude-opus-4-5` ID) was deprecated on 2026-11-23 with retirement on 2027-01-22 — inside the 90-day window, and the ID is legacy-accepted in ContextualWP. Acted on this cycle (see below). `claude-sonnet-4-5-20250929` retires today, 2026-11-30, exactly as the plugin's legacy map and README record; nothing further is needed. The three tier IDs remain Active (`claude-opus-4-7` not sooner than 2027-04-16, `claude-sonnet-4-6` 2027-02-17, `claude-haiku-4-5-20251001` not sooner than 2026-10-15 with no deprecation announced). No new API version beyond `2026-10-21`.
- **OpenAI** (developers.openai.com/api/docs/deprecations): two announcements since cycle 7. `gpt-image-2` (2026-11-10, shutdown 2027-02-10) — the plugin uses no image models. EU-data-residency `service_tier: fast`/`priority` for GPT-5.2/5.4/5.4-mini (2026-11-18, shutdown 2027-01-11) — the plugin never sends `service_tier` (verified by searching `includes/`). The plugin's tiers (`gpt-5.5`, `gpt-5.4-mini`, `gpt-6-luna`) have no announced shutdown. The 2025 `gpt-5` snapshots shut down 2026-12-11 (eleven days away) and remain correctly dated in the legacy map, never used as fallbacks; documented legacy behaviour, nothing further needed.
- **Mistral** (docs.mistral.ai models overview): unchanged since D-019. `mistral-small-2603` and Mistral Large 4 are current; `mistral-medium-3-5` and `mistral-large-2512` remain deprecated with retirement 2027-04-30 and are correctly dated in the legacy map; no mid-tier Medium successor has appeared (D-019's re-split trigger is not met).
- **PHP** (php.net/supported-versions, 2026-11-30): 8.6 released 2026-11-19; 8.3 (the ecosystem minimum) has security support to 2027-12-31; 8.2 reaches end of life 2026-12-31 — nothing in the ecosystem targets 8.2. No repository change follows.
- **WordPress** (wordpress.org/news): 7.1.5 (security, 2026-11-18) is current stable; 7.2 reached RC3 on 2026-11-24 but is not final, so the F-5 revisit moment (a 7.2 final release triggering the "tested up to" refresh proposal) has not arrived; it is likely to arrive before the next cycle.

## What was done

- **[contextualwp #12](https://github.com/kwd-it/contextualwp/pull/12)** (AUTONOMOUS under `governance/ai-provider-currency.md`; one of the three autonomous slots): `claude-opus-4-5` classified as retiring with the vendor's 2027-01-22 date, mirroring the existing `claude-sonnet-4-5` handling — the ID stays accepted as a legacy saved setting and is never selected or offered automatically; tiers, defaults and request behaviour unchanged. README, changelog and tests updated; full suite passes (133 tests, 342 assertions, 9 expected skips); Codex review of the diff found no material findings (reviewed head 58584bc). The diff touches runtime code, so it is outside D-016: **merge is the owner's**.
- `ecosystem/compatibility.md` updated for Pack v0.4.9 (this record's branch).
- This record.

## Deferred AUTONOMOUS work

- F-13 remainder: targeted stub-based tests for the Pack's relationship, interpretation, schema-extension and structural-detection services. Still deferred on the cycle 6 judgement of proportion: open-ended test authoring rather than bounded housekeeping, and nothing this cycle made it urgent.

## Areas with nothing to report

- Cross-project compatibility at current versions: the Pack 0.4.9 ordering change is invisible to the Console's keyed ingest; no field, enum, pagination or permission change on any interface.
- Housebuilder Pack and Console AI usage: none.
- Dependency currency: locks refreshed within constraints on 2026-11-02 (cycle 6, merged by the owner); nothing new warrants another refresh this cycle.
- Testing and CI: all three suites pass in this run; both plugins' GitHub Actions are green at their default branch heads; the Console has no CI by design (local run is the gate).
- Security and performance beyond the standing F-10/F-11 findings: no new evidenced concern.
- Proposals: [issue #5](https://github.com/kwd-it/contextual-stewardship/issues/5) (F-2(b) catalogue refresh) remains `status:deferred` per D-018; its revisit triggers (a `gpt-5.5` or `gpt-5.4-mini` deprecation) were checked this cycle and are not met.
- Documentation drift: the plugin's model-catalogue source comments match the vendor facts verified this run; Pack 0.4.9's header, `composer.json`, minimum core constant and README agree.
- Public repository privacy: nothing private found in the changes reviewed this cycle.

## Areas checked

Ecosystem health; cross-project compatibility; dependencies, runtime and platform currency; AI provider, model and API currency; testing and CI; documentation drift; security and performance; technical debt; workflow and product opportunities; public repository privacy.

## Boundaries observed

No version bumped, no tag, release or deployment, no governance file changed, the reference implementation untouched, no merge to any product default branch this cycle. Product work landed only as a reviewed task branch and pull request awaiting the owner. The stewardship changes are this record and the compatibility update, written on a task branch; they reach `main` only after the Codex review of the branch's diff, under this repository's own instructions.
