---
name: fact-verification
description: Claim-level evidence and verification rules for MinuteMind documentaries (XPENG IRON) — claim CSV schema, four evidence categories, spec-version discipline, superlative policy. Use when researching or auditing factual statements for narration.
---
# Fact verification (MinuteMind)

## Claim schema (CSV, UTF-8)
`claim_id,claim,category,status,source_url,publisher,pub_date,event_date,evidence_quote,generation_or_version,notes,narration_use`

- `claim_id`: `C-001`… (researcher), `I-001`… (fact-checker). The lead merges them into `RESEARCH/verified_claims.md`.
- `category`, one of:
  - `VERIFIED_DEMONSTRATION`: shown in an identifiable, genuine demo. Name the event and the video timestamp.
  - `OFFICIAL_ANNOUNCEMENT`: XPENG says, plans or claims it.
  - `INDEPENDENT_FACT`: confirmed by a credible source that is not XPENG and not a rewritten press release.
  - `FUTURE_POSSIBILITY`: reasoned potential, never a promise.
- `status`: `confirmed` | `company_only` | `disputed` | `outdated` | `unverified`
- `narration_use`: `use` | `use_attributed` ("XPENG says…") | `omit`
- `evidence_quote`: verbatim text from the source, ≤ 40 words. If it is a paraphrase, label it PARAPHRASE.

## Discipline
1. **Version-tag every spec.** Each figure belongs to one generation: IRON 2024 (AI Day, 6 Nov 2024), the new IRON (AI Day, Nov 2025) or IRON 2026 (production version), or a later revision. Never merge figures across generations.
2. **DoF:** record whether the figure counts one hand or both, and whether the whole-body figure includes the hands. If this cannot be resolved, use `omit`.
3. **Battery:** "solid-state" must state whether it is installed, under development or only a plan, and the date.
4. **Dates:** keep the publication date separate from the event date. Today's date is in CONTEXT.md, so check what is still in the future.
5. **Superlatives** ("world's first", "most advanced", "human-like"): attribute them ("XPENG calls it…") or drop them.
6. **Demos:** note whether a demo is choreographed, teleoperated, supervised or on a stage. A demo never proves general autonomy.
7. **Syndication:** if three outlets reprint one press release, that is one source.
8. **Fetching:** if a page fails, record `unreachable` and the date. Never fill gaps from memory.
