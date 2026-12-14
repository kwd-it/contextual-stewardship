# Stewardship cycle 9 outcome: 2026-12-14

Combined assessment and outcome record for the ninth stewardship cycle, fired by the weekly schedule with no run-specific payload. External facts were verified on 2026-12-14 against the sources named; repository facts by reading the repositories and running every test suite in the Routine's cloud environment. The [initial assessment](2026-10-10-initial-assessment.md) remains the reference for findings not restated here.

## Capability gates

Both gates in `governance/routine.md` held: `tooling/codex/setup.sh` exited 0 in this run (13 seconds, proxy network secret, no credential visible), and the recorded cloud verification of 2026-10-11 stands. The run operated in AUTONOMOUS-to-PR mode.

## The 2026-12-07 cycle

Cycle 8 could not tell whether the scheduled Mondays it missed had fired. This run checked the owner-approvals workflow history: a `workflow_dispatch` run at 2026-12-07 09:19:42 UTC matches the end-of-cycle dispatch of a Routine run fired at the Monday 09:07 schedule, and no commits, issues or pull requests accompanied it, which is what a quiet cycle between the ContextualWP v1.3.8 release (2026-11-30) and the Console v1.3.0 release (2026-12-11) would leave behind. The API cannot distinguish the Routine's dispatch from a manual one, so this is inference, not proof, and it says nothing about the November gaps (2026-11-16 and 2026-11-23), which remain unexplained. Cycle 8's suggestion stands: if the owner has not already confirmed the Routine's schedule state in the Claude UI, that one check would settle it.

## Versions at time of assessment

| Product | Default branch head | Latest tag | Last commit | Tests (PHP 8.3, this run) |
|---|---|---|---|---|
| ContextualWP | `main` @ d9feff3 | v1.3.8 | 2026-11-30 | 150 tests, 360 assertions, pass (9 skips, as expected with the stub bootstrap) |
| Housebuilder Pack | `main` @ f883200 | v0.4.9 | 2026-11-26 | 83 tests, 177 assertions, pass |
| Contextual Console | `master` @ 8a9ed1d | v1.3.0 | 2026-12-11 | 467 tests, 2241 assertions, pass |

No open pull requests existed in any repository at the start of the run; no `Merge: automatic` pull requests from earlier runs remained to re-evaluate. CI is green on every default branch head, now including the Console, which gained a GitHub Actions Pest workflow (PHP 8.3 and 8.4) in v1.3.0.

## Summary

A healthy fortnight with two releases already recorded by the sessions that made them (ContextualWP v1.3.8 on 2026-11-30, Contextual Console v1.3.0 on 2026-12-11; the compatibility matrix was updated then and needs no change now). Two things fell to this cycle: WordPress 7.2 went final on 2026-12-08, meeting the recorded F-5 revisit trigger, so the compatibility-refresh proposal is now open as [issue #10](https://github.com/kwd-it/contextual-stewardship/issues/10); and the Console's 24 open Dependabot alerts, all on the axios npm range, are addressed by one autonomous pull request awaiting the owner. No model, API or platform fact requires any other action.

## Changes since cycle 8

- **ContextualWP v1.3.8** released by the product owner on 2026-11-30 (tag `v1.3.8` at d9feff3), carrying the two reviewed pull requests from cycle 8 and the release-readiness work recorded in [2026-11-30-contextualwp-release-readiness.md](2026-11-30-contextualwp-release-readiness.md) and D-020/D-021. Matrix updated on 2026-11-30.
- **Contextual Console v1.3.0** released and deployed on 2026-12-11 under a one-time owner authorisation, recorded in [2026-12-11-console-v1-3-0-release.md](2026-12-11-console-v1-3-0-release.md). Matrix updated on 2026-12-11. The release also added the Console's first CI workflow (GitHub Actions Pest on PHP 8.3 and 8.4), superseding earlier statements here that the Console has no CI.
- No other commits, tags, releases, issues or pull requests in any product repository.

## Currency verification (2026-12-14)

- **Anthropic** (platform.claude.com/docs/en/about-claude/model-deprecations): no new deprecation since cycle 8. `claude-opus-4-5` remains deprecated with retirement 2027-01-22; v1.3.8 already ships the D-020 handling, so nothing further is needed before that date. The plugin's tier IDs remain Active: `claude-opus-4-7` (not sooner than 2027-04-16), `claude-sonnet-4-6` (2027-02-17), `claude-haiku-4-5-20251001` (its "not sooner than 2026-10-15" floor has passed with no deprecation announced). `claude-sonnet-4-5` retired on 2026-11-30 exactly as the legacy map records. No new API version beyond `2026-10-21`.
- **OpenAI** (developers.openai.com/api/docs/deprecations): two announcements since cycle 8, `gpt-realtime-2` and `gpt-live-1` (both 2026-12-01, shutdown 2027-06-01); the plugin uses neither realtime nor live models. The 2025 `gpt-5` snapshots shut down on 2026-12-11 as scheduled; they are correctly dated in the plugin's legacy map and were never fallbacks, so documented legacy behaviour covers it. `gpt-5.5`, `gpt-5.4-mini` and `gpt-6-luna` have no announced shutdown, so the [issue #5](https://github.com/kwd-it/contextual-stewardship/issues/5) revisit triggers (D-018) are not met.
- **Mistral** (docs.mistral.ai models overview): unchanged since D-019. `mistral-small-2603` and Mistral Large 4 current; `mistral-medium-3-5` and `mistral-large-2512` deprecated with retirement 2027-04-30, matching the legacy map; still no mid-tier Medium successor, so the D-019 re-split trigger is not met.
- **PHP** (php.net/supported-versions, snapshot dated 2026-12-14): 8.3, the ecosystem minimum, has security support to 2027-12-31; 8.2 reaches end of life on 2026-12-31 and nothing in the ecosystem targets it. No change follows.
- **WordPress** (wordpress.org/news): **7.2 "Vince" released 2026-12-08** and is current stable. This meets the F-5 revisit trigger cycle 8 anticipated; acted on below. The Pack's header still says `Tested up to: 6.8`.
- **Dependabot** (GitHub API, this run): 24 open alerts on the Console, every one on the npm `axios` range in `package.json` (vulnerable ranges all within `>= 1.0.0, < 1.20.0`; highest first-patched version 1.20.0; the committed constraint `>=1.11.0 <=1.14.0` resolved inside every one). No alerts on the plugins. Acted on below.

## What was done

- **[contextual-console #9](https://github.com/kwd-it/contextual-console/pull/9)** (AUTONOMOUS dependency housekeeping within the existing major; one of the three autonomous slots): the axios devDependency constraint moves from `>=1.11.0 <=1.14.0` to `^1.20.0`, clearing the range every open Dependabot alert points at. axios is a frontend dependency Vite bundles into the browser asset; the PHP application does not use it. Validated in this run: `npm install` (resolves 1.22.0) and `npm run build` pass, and the Pest suite passes. Codex review of the diff: no material findings (one low-severity wording correction applied and re-reviewed). The diff touches `package.json`, so it is outside D-016: **merge is the owner's**. This was also the follow-up recorded in the v1.3.0 release record.
- **[Issue #10](https://github.com/kwd-it/contextual-stewardship/issues/10)** (PROPOSE FIRST): proposal to test both plugins on WordPress 7.2 on a non-client site and refresh the Pack's `Tested up to` header (F-5(a) revisit), with the optional F-5(b) decision (ContextualWP WordPress headers) attached since it is the same test run.
- This record.

## Deferred AUTONOMOUS work

- F-13 remainder: targeted stub-based tests for the Pack's relationship, interpretation, schema-extension and structural-detection services. Still deferred on the cycle 6 judgement of proportion; nothing this cycle made it urgent.

## Areas with nothing to report

- Cross-project compatibility at current versions: no field, enum, pagination or permission change on any interface since the matrix was last updated (2026-12-11).
- Housebuilder Pack and Console AI usage: none.
- Dependency currency beyond the axios item above: Composer locks current within constraints; nothing warrants a refresh this cycle.
- Testing and CI: all three suites pass in this run; GitHub Actions are green on all three default branch heads.
- Security and performance beyond the standing F-10/F-11 findings: no new evidenced concern.
- Documentation drift, with one small exception noted for the owner: the Console's `CLAUDE.md` still says "There is no CI. The local test run is the gate", which v1.3.0's Actions workflow has overtaken. Instruction files are outside the Routine's authority, so this is left to the owner as a one-line correction at their convenience (the local run remains the landing gate either way; no decision is needed, so it is recorded here rather than as an issue).
- Public repository privacy: nothing private found in anything reviewed this cycle.

## Areas checked

Ecosystem health; cross-project compatibility; dependencies, runtime and platform currency; AI provider, model and API currency; testing and CI; documentation drift; security and performance; technical debt; workflow and product opportunities; public repository privacy.

## Boundaries observed

No version bumped, no tag, release or deployment, no governance file changed, the reference implementation untouched, no merge to any product default branch this cycle. Product work landed only as a reviewed task branch and pull request awaiting the owner. The stewardship changes are this record, written on a task branch; it reaches `main` only after the Codex review of the branch's diff, under this repository's own instructions.
