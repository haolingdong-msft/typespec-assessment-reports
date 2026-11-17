# TypeSpec Assessment Reports

The [main dashboard](https://haolingdong-msft.github.io/typespec-assessment-reports/)
lists all **34 fresh PR reassessments** and preserves the earlier pinned
Python/Java downstream-alignment analysis as a separate view.

- **28** PRs produced guarded, finalized assessment reports.
- **6** PRs remain blocked before guarded finalization because their historical baseline project cannot produce required compiler or contract artifacts.
- **10** Passed, **9** Failed, and **15** Unknown.
- Fresh reassessment findings: **107** total (43 REST, 33 downstream SDK, 6 Azure Guidelines, and 25 Documentation Completeness).

The report index uses the retained structured reassessments plus the November 6 AI source-review refreshes for PRs #43918, #44288, #44988, and #46679. PR #45678 retains its validated report because its historical structured finding uses an unsupported semantic match basis in the latest renderer. The downstream
alignment categories remain the earlier pinned comparison and are labeled as
such; they were not automatically reclassified from the fresh finding counts.

Machine-readable artifacts:

- [Generated SDK alignment data](https://haolingdong-msft.github.io/typespec-assessment-reports/alignment-data.json)
- [Reviewed SDK alignment curation](https://haolingdong-msft.github.io/typespec-assessment-reports/alignment-curation.json)
- [Fresh dashboard rows](https://haolingdong-msft.github.io/typespec-assessment-reports/reports.json)
- [Fresh publication manifest](https://haolingdong-msft.github.io/typespec-assessment-reports/publication-manifest.json)
- [Previous dashboard rows](https://haolingdong-msft.github.io/typespec-assessment-reports/legacy-reports.json)
- [Pinned Python/Java changelog evidence](https://haolingdong-msft.github.io/typespec-assessment-reports/changelog-evidence.json)

`alignment-curation.json` contains the reviewed classification, explicit root
cause category and explanation, related spec PR attribution, and SDK evidence
association for each retained report. Root cause distinguishes spec-authored
contract changes from TypeSpec migrations, language-specific SDK
surfaces, aggregated releases, unavailable mappings, and blocked assessments.
The generated `sdkReleaseIncludesSameApiVersionSpecPrs` flag identifies mapped
SDK releases with attributed changes from other spec PRs that update the same
API version as the assessed PR. Each qualifying relation records the exact
`apiVersion`; different-version changes, SDK-only configuration, and later
compatibility mitigation remain related context but do not enter this filter.
The Downstream analysis page exposes the flag as an independent SDK release
scope filter across all alignment categories.
Each analysis card also states whether the neutral TCGC downstream assessment
detected a breaking change, detected no breaking change, or was not assessed.
The report index and downstream analysis cards display **Python SDK regeneration**
from `reports.json`: `true` means **Observed**, `false` means **Not observed**,
and `null` means **Unverified**. This records regeneration in the associated
Python SDK PR, not causation by the assessed spec PR or a shipped SDK release.
Not observed is limited to the evidence snapshot and does not prove no rerun
occurred. Regeneration is independent of the assessment compatibility verdict.
For a release with SDK breaking changes but no TCGC candidate, classify an
explicit TypeSpec migration first. If migration is excluded, attribute the
difference to an aggregated SDK release when the breaking item is traced to
another spec PR; use a language-specific category only when the current PR has
direct evidence of causing that generated-language surface change.
Generate the dashboard-ready artifact after updating its inputs:

```shell
node scripts/generate-alignment-data.mjs
```

Verify that the committed artifact is valid and current:

```shell
node scripts/generate-alignment-data.mjs --check
```

The main dashboard loads `alignment-data.json` at runtime, so publish the
generated artifact and `index.html` together. Validate their data contract and
the dashboard's inline JavaScript before publishing:

```shell
node scripts/check-dashboard.mjs
```

The full structured result for PR #44988 is published as
`assessment.json.gz` because the uncompressed report exceeds GitHub's
per-file size limit.

The overall safety verdict covers REST and downstream SDK compatibility only.
Azure Guidelines and Documentation Completeness remain independently reported.
A blocked result is never presented as a compatibility pass.

## November 17 unified AI-stage source association benchmark

The [unified AI-stage benchmark page](cohorts/option-a-ai-source-association-2026-11-17/)
publishes four validated reports generated across stacked PRs
[Azure/azure-rest-api-specs#48279](https://github.com/Azure/azure-rest-api-specs/pull/48279)
and
[Azure/azure-rest-api-specs#48030](https://github.com/Azure/azure-rest-api-specs/pull/48030)
using `gpt-5.6-sol-fast`. Compatibility judgment (Step 2a) and post-judgment
TypeSpec source association (Step 2b) run sequentially inside a single AI turn,
eliminating the separate post-judgment agent session while keeping rejected
candidates out of source prompts.

| Azure/azure-rest-api-specs PR | Report | Unified AI stage | Active phase total | Observed E2E |
| --- | --- | ---: | ---: | ---: |
| 46679 | [Report](reports/pr-46679-ai-source-association-2026-11-17/) / [JSON](reports/pr-46679-ai-source-association-2026-11-17/assessment.json) | 2.78 min | 5.17 min | 6.85 min |
| 44988 | [Report](reports/pr-44988-ai-source-association-2026-11-17/) / [JSON (gzip)](reports/pr-44988-ai-source-association-2026-11-17/assessment.json.gz) | 3.66 min | 13.27 min | 13.64 min |
| 44288 | [Report](reports/pr-44288-ai-source-association-2026-11-17/) / [JSON](reports/pr-44288-ai-source-association-2026-11-17/assessment.json) | 2.15 min | 3.57 min | 4.11 min |
| 43918 | [Report](reports/pr-43918-ai-source-association-2026-11-17/) / [JSON](reports/pr-43918-ai-source-association-2026-11-17/assessment.json) | 1.96 min | 3.72 min | 4.06 min |

See the cohort
[performance JSON](cohorts/option-a-ai-source-association-2026-11-17/performance.json)
for full stage timings, input byte sizes, source attribution outcomes (`36/36 = 100%`),
and comparisons against both the November 16 two-stage baseline (`-28.6%` AI stage)
and Option B single-call joint schema (`-26.0%` AI stage).

## November 16 sequential four-PR benchmark

The [sequential benchmark page](cohorts/sequential-benchmark-2026-11-16/)
publishes four validated reports generated by PR
[Azure/azure-rest-api-specs#48030](https://github.com/Azure/azure-rest-api-specs/pull/48030)
at commit `17383abe9c5034a101b0aa5f508fdd2468e9123f`. The PRs ran strictly
sequentially in this order: #46679, #44988, #44288, and #43918.

| Azure/azure-rest-api-specs PR | Report | Active phase total | Observed E2E |
| --- | --- | ---: | ---: |
| 46679 | [Report](reports/pr-46679-sequential-2026-11-16/) / [JSON](reports/pr-46679-sequential-2026-11-16/assessment.json) | 20.02 min | 46.70 min |
| 44988 | [Report](reports/pr-44988-sequential-2026-11-16/) / [JSON (gzip)](reports/pr-44988-sequential-2026-11-16/assessment.json.gz) | 15.47 min | 16.59 min |
| 44288 | [Report](reports/pr-44288-sequential-2026-11-16/) / [JSON](reports/pr-44288-sequential-2026-11-16/assessment.json) | 4.08 min | 5.18 min |
| 43918 | [Report](reports/pr-43918-sequential-2026-11-16/) / [JSON](reports/pr-43918-sequential-2026-11-16/assessment.json) | 4.07 min | 4.72 min |

Active phase total includes preparation, fresh Stage 1 and Stage 2 execution,
and finalization. Observed E2E additionally includes process launch, handoffs,
report serving, and interruptions. PR #46679's observed E2E contains a measured
session interruption, so use its active phase total for directional baseline
comparison. See the cohort
[performance JSON](cohorts/sequential-benchmark-2026-11-16/performance.json)
for stage timings, baselines, findings, and limitations.

## November 9 two-stage reports

These are the existing two-stage runs, not reruns against the later stacked
preview-only policy. They are published separately so the dashboards and
historical reports retain their existing data and navigation.

| Azure/azure-rest-api-specs PR | HTML report | Structured result | REST / SDK findings |
| --- | --- | --- | --- |
| 46679 | [Report](reports/pr-46679-two-stage-2026-11-09/) | [JSON](reports/pr-46679-two-stage-2026-11-09/assessment.json) | 4 / 10 |
| 44988 | [Report](reports/pr-44988-two-stage-2026-11-09/) | [JSON (gzip)](reports/pr-44988-two-stage-2026-11-09/assessment.json.gz) | 6 / 3 |
| 44288 | [Report](reports/pr-44288-two-stage-2026-11-09/) | [JSON](reports/pr-44288-two-stage-2026-11-09/assessment.json) | 4 / 4 |
| 43918 | [Report](reports/pr-43918-two-stage-2026-11-09/) | [JSON](reports/pr-43918-two-stage-2026-11-09/assessment.json) | 0 / 0 |

PR 43918 remains **unknown/blocked**, with source AI skipped; zero findings do
not mean compatibility passed. PR 46679 includes the repaired REST
`CloudAccountProperties` owner, complete model source with `@removed`, and
reciprocal affected-intent links.

[Publication metadata](two-stage-publication-manifest.json) records source and
published hashes, run identities, verdicts, and sanitization. HTML reports are
published unchanged. JSON downloads replace local workspace/artifact path
prefixes with placeholders; assessment content and canonical public code links
are preserved. The PR 44988 JSON download is gzip-compressed to stay below
GitHub's per-file size limit.

## November 10 provenance-fixed report

The fresh scoped repair for Azure/azure-rest-api-specs PR 46679 is available as
[HTML](reports/pr-46679-provenance-fixed-2026-11-10/) and
[JSON](reports/pr-46679-provenance-fixed-2026-11-10/assessment.json), with
[publication metadata](reports/pr-46679-provenance-fixed-2026-11-10/publication.json).
It retains **7 REST and 12 SDK findings**, with **19/19 complete source mappings**
and no unresolved source mappings. Compatibility remains **failed**, with
partial evidence coverage; successful report generation is not a compatibility pass.

The generated `CloudAccountUpdate` and `CloudAccountUpdateProperties` removals
are independently retained, not treated as a rename. Their model cards include
the complete baseline/current `CloudAccounts` operation/template source showing
`ArmCustomPatchAsync`, `ResourceUpdateModel`, and `ArmResourcePatchAsync`.
The HTML is unchanged from the supplied report; JSON uses the documented
path-only sanitization. Earlier reports, dashboard data, and history are preserved.

## November 11-12 reassessment cohort

The [four-row performance/status page](cohorts/reassessment-2026-11-11/) publishes
the conflict-resolved runtime cohort: **three validated reports and one blocked
attempt**, with historical-to-fresh stage/input comparisons and timing caveats.
The [performance JSON](cohorts/reassessment-2026-11-11/performance.json) records
the measured stages, actual E2E boundaries, input sizes, and limitations.

| Azure/azure-rest-api-specs PR | New cohort result | REST / SDK findings |
| --- | --- | --- |
| 46679 | [Report](reports/pr-46679-reassessment-2026-11-11/) / [JSON](reports/pr-46679-reassessment-2026-11-11/assessment.json): compatibility failed, partial evidence coverage | 7 / 12 |
| 44988 | [Blocked diagnostic/performance summary](cohorts/reassessment-2026-11-11/pr-44988.html): **no validated report or successful E2E** | Unavailable / provisional only |
| 44288 | [Report](reports/pr-44288-reassessment-2026-11-11/) / [JSON](reports/pr-44288-reassessment-2026-11-11/assessment.json): compatibility failed, complete evidence coverage | 4 / 2 |
| 43918 | [Report](reports/pr-43918-reassessment-2026-11-11/) / [JSON](reports/pr-43918-reassessment-2026-11-11/assessment.json): passed for the selected stable-version pair, source AI skipped | 0 / 0 |

These are wall-time observations, not pure provider compute or a controlled
speedup benchmark. PR 44988's observed failed-attempt E2E includes a separately
measured overnight inactive/scheduling gap; reduced evidence coverage is not an
optimization claim. Fleet's result applies to `2025-03-01` to `2026-06-01`, not a
blanket preview exemption. Earlier reports and dashboard data remain unchanged.
