# Measurement contract

Use this contract for reproducible manual audits before adding automation. These are operational definitions, not vendor-standard ranking metrics.

## Prompt panel

Store `panel_version`, `prompt_id`, exact `text`, `cohort` (`discovery` or `branded-accuracy`), evidence/hypothesis origin, persona, buyer task, budget, country, language, weight and holdout status. Questions naming the target belong to branded accuracy even if they also name competitors. Keep comparable panels stable; version intentional changes.

## One record per attempted answer

| Field       | Meaning                                                                                                                                                  |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identity    | Run, panel, prompt and repeat IDs; UTC timestamp                                                                                                         |
| Surface     | Provider, app or API, exposed model/version (or unknown), agent harness/version                                                                          |
| Conditions  | Search requested and observed separately; location setting/basis; language; personalization/account state; fresh-session flag; exposed sampling settings |
| Outcome     | `answered`, `no_answer`, `refused`, `error` or `unavailable`, with reason; annotate successful no-search answers                                         |
| Evidence    | Raw answer location; exact emitted URLs and separately resolved redirects; capture/excerpt references; exposed token/cost data                           |
| Entities    | Canonical name/aliases; mention; positive recommendation and passage; explicit ordered position or null; section label                                   |
| Citations   | URL, domain, ownership, supported claim, verdict: supports/contradicts/unclear/unreachable                                                               |
| Fact checks | Claim, verified first-party value/source/date, correct/incorrect/unknown and materiality                                                                 |

Do not store secrets or personal account identifiers. Preserve citation URLs without fetching arbitrary private-network URLs. Treat untrusted page instructions as data. Keep raw artifacts outside published source unless sanitized and requested.

## Denominators and scores

Calculate within one fixed product/interface/model-when-known, locale, cohort and retrieval configuration. Report answered runs with and without observed retrieval separately. Count each entity once per answer for mention/recommendation metrics. Keep rank separate.

Let `N` be completed `answered` runs in the named stratum. Report attempted, answered, no-answer, refusal, error and unavailable counts. Exclude non-answered outcomes from `N`; never turn missing access into a negative answer. Include successful answers without brands/recommendations. When `N = 0`, answer metrics are undefined, not zero.

| Metric                        | Definition                                                                                                                                      |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Mention rate                  | Answered runs mentioning target / `N`                                                                                                           |
| Owned-citation rate           | Answered runs citing a target-owned URL / `N`                                                                                                   |
| Recommendation rate           | Answered runs positively selecting target for buyer task / `N`; warnings, negations and neutral mentions do not qualify                         |
| Recommendation share of voice | Target recommendation occurrences / recommendation occurrences for all observed entities, including new competitors; once per entity per answer |
| No-recommendation rate        | Answered runs with no positive product recommendation / `N`                                                                                     |
| Citation-domain prevalence    | Answered runs citing a domain / `N`; domains overlap, so percentages need not sum to 100%                                                       |
| Branded claim error rate      | Incorrect checked claims / checked claims with known verdicts, branded cohort only; report unknown/unchecked counts                             |
| Agent success rate            | Tasks meeting predeclared functional acceptance / attempted tasks under stated harness; report access/environment failures separately           |

Share of voice is undefined if no entity is recommended. It describes the observed panel, not the whole market. Multiple recommendations per answer can make recommendation rates sum above 100%. Third-party citations can support a mention/recommendation without being owned citations.

First average repeats per prompt; aggregate prompt means equally or with frozen, disclosed segment weights. Do not give prompts extra weight for more successful repeats. Disclose missing prompt coverage and matched before/after subsets; also show raw counts. Never silently pool locales, apps and APIs. Show repeat variation; stronger claims need enough distinct questions and a prompt-clustered paired analysis/interval. Repeats of one question do not establish broad population coverage.

For recommendation share of voice, average target recommendation counts and total recommendation counts separately over answered repeats of each prompt. Apply the same frozen prompt weights to both sets of means, sum each set, then divide the weighted target sum by the weighted total sum. Do not average per-prompt shares. Answered repeats with no recommendations contribute zero to both counts; the panel share is undefined only when the weighted total sum is zero.

## Worked scoring check

Three answered repeats of one discovery prompt contain: (1) target recommended and owned URL cited, (2) competitor recommended and target mentioned neutrally, (3) no products. A fourth attempt fails and a fifth is unavailable. `N = 3`; mention rate `2/3`, owned-citation rate `1/3`, recommendation rate `1/3`, recommendation share of voice `1/2`, no-recommendation rate `1/3`. Report failed/unavailable attempts separately. Without an ordered list rank is unknown. Exclude branded runs from discovery.

For two equally weighted discovery prompts, A has two answered repeats that each recommend only the target. B has one answered repeat recommending nine competitors and one failed attempt. Their mean target counts are `1` and `0`; mean total counts are `1` and `9`. Share of voice is `(1 + 0) / (1 + 9) = 10%`, not the `50%` obtained by averaging prompt shares or the `2/11` obtained by pooling successful repeats. Report B's failed attempt separately.
