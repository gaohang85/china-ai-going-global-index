
# China AI Going Global Index - methodology

## China AI Going Global Index — Methodology

Issue: Issue 2026-11 (for example `Issue 2026-12`) · Data month: 2026-11 (calendar month, UTC) · Version: 1.0 Status: the definitions of issue 2026-11. A metric whose definition is still changing is not published.

### 1. Scope and purpose

This index tracks **monthly change and overseas word of mouth** for Chinese AI companies and products. It is not a ranking and it does not score quality: there is no composite score, no weighting and no ordinal position. Each issue lists what changed during the month and what the public evidence says, with a source link and a fetch timestamp for every number.

Out of scope: traffic estimates, app-store download estimates, benchmark leaderboards we do not own, API price tables, and any figure whose source forbids redistribution.

### 2. Entity universe

- A company is in scope when it is a Chinese AI company or the maker of a Chinese AI product with an overseas-facing offering, and when chinargzn.com publishes an English company page for it at `https://chinargzn.com/en/companies/<slug>/`.
- The `company` column of `data.csv` is that slug, so every row joins to an existing entity page.
- v0 covers 20 companies: 20 companies listed in `companies.json`. Selection rule for v0: the 10 pilot companies of the chinargzn overseas profile programme, plus 10 companies chosen for application-layer coverage.
- Entity mapping (aliases, GitHub org, Hugging Face org, English Wikipedia title, official pricing page) is published in `companies.json`. Renames are recorded there, for example Hugging Face `THUDM` → `zai-org` for Zhipu AI.

### 3. Metric definitions

All windows are the calendar month 2026-11 in UTC, from `2026-11-01T00:00:00Z` (inclusive) to the first instant of the following month (exclusive). `as_of` is the UTC time the row was fetched.

#### 3.1 `hn_story_mentions`

- Definition: number of distinct Hacker News stories created during the month whose **title or URL contains the company alias** (case-insensitive substring), counted from de-duplicated story IDs.
- Unit: stories (integer).
- Source: Hacker News Search API (Algolia), `https://hn.algolia.com/api/v1/search`.
- URL pattern: `?query=<alias>&tags=story&typoTolerance=false&numericFilters=created_at_i>=<start_unix>,created_at_i<<end_unix>&hitsPerPage=1000`. The `source_url` column holds this whole-window URL.
- Method:
  1. The server query does **not** use `restrictSearchableAttributes` (it is honoured inconsistently) and sets `typoTolerance=false`.
  2. `hitsPerPage=1000` retrieves at most 1000 hits per query, so when `nbHits` exceeds 1000 the month window is split in half and the halves are queried separately; the ID sets are then merged. No alias needed this in the 2026-11 window.
  3. The alias match is done client-side: a hit counts only when its `title` or `url` contains the alias. This removes matches the server made in other fields.
  4. Value = the number of distinct `objectID` values.
- Archive and verification: every issue archives the raw API responses **and** the sorted ID list, each with a SHA-256 sidecar. Verification of a published value relies on that archive.
- Cadence: once per issue, after the month closes.
- Evidence for this definition: on 2026-12-17 and 2026-12-18 each alias was fetched twice per day, 90 seconds apart; four snapshots, 60 per-alias comparisons, every ID set identical. Counting the server's own result set without the changes above was not stable (8 of 20 aliases changed within two minutes).
- Abandoned alternative: Algolia's `nbHits` field was evaluated and abandoned because the count drifts and is not reproducible (the same URL returned 82, 76 and 71 for one alias and 2054, 2125 and 3186 for another within one hour; a third alias went from 61 to 7). It was never published as a value.
- Caveats: one alias per company. A common-word or product-name alias makes the value an upper bound (`low`); a narrow alias makes it a lower bound (`low`). The count is sparse (2026-11: 9 of 20 aliases are 0), so it is presented as one column, not a headline number.

#### 3.2 `wikipedia_en_pageviews`

- Definition: total pageviews of the company's English Wikipedia article by user agents during the month.
- Unit: views (integer).
- Source: Wikimedia Pageviews API, `https://wikimedia.org/api/rest_v1/metrics/pageviews/per-article/...`.
- URL pattern: `.../per-article/en.wikipedia/all-access/user/<Title_with_underscores>/daily/<YYYYMMDD>/<YYYYMMDD>`.
- Value: sum of `items[].views`.
- Cadence: once per issue. The URL must contain the `daily` granularity segment; without it the API returns 404.
- Caveat: the canonical article title is used. A title that needed resolution (for example `Z.ai` for Zhipu AI, `MiniMax Group` for MiniMax) is marked `medium`. A company with no English article is `na`.

#### 3.3 `github_stars_total`

- Definition: sum of `stargazers_count` over the public, non-fork repositories of the company's GitHub organisation.
- Unit: stars (integer).
- Source: GitHub REST API, `https://api.github.com/orgs/<org>/repos?per_page=100&type=public&page=1`. If the account is a user rather than an organisation, `https://api.github.com/users/<login>/repos` is used instead and the row is marked `medium`.
- Aggregation: follow `page=1..n` until a page returns fewer than 100 repositories, maximum 5 pages (500 repositories). Forks are excluded.
- Cadence: once per issue. Unauthenticated requests are limited to 60 per hour per IP.
- Caveat: this is a point-in-time snapshot and grows over time. If the 500-repository cap is hit, the row is marked `low` and the value is truncated.

#### 3.4 `hf_model_downloads_30d`

- Definition: sum of the `downloads` field over all public models of the company's Hugging Face organisation.
- Unit: downloads (integer).
- Source: Hugging Face Hub API, `https://huggingface.co/api/models?author=<org>&limit=1000`.
- Cadence: once per issue.
- Caveat: Hugging Face reports a **rolling 30-day** window, not the calendar month, so every row of this metric is marked `estimate`. If the organisation has more than 1000 models the row is marked `low` and the value is truncated. Downloads include automated pulls and are not users.

#### 3.5 `usd_pricing_published`

- Definition: whether the company publishes prices in USD on an official page of its own (not a third-party listing).
- Unit: enum `yes` / `no` / `unknown`.
- Source: the official pricing or store page named in `companies.json`.
- Method: the page is fetched once and visible text is extracted.
  - `yes` / `high` when a USD amount is present in visible text (`$1,234`, `USD 12`, `12 USD`).
  - `yes` / `medium` when a USD amount appears only in embedded markup.
  - `no` / `medium` when prices are present but none is in USD.
  - `unknown` / `low` when no price in any currency is present in the server HTML (usually a script-rendered page), because the page cannot be confirmed either way.
  - `unknown` / `na` when no official pricing page is identified.
- Caveat: `no` means "no USD price found on the page we checked", not "not available overseas". A USD price on a page is not evidence of overseas availability.

### 4. Data sources and terms

| Source | Used for | Terms |
| --- | --- | --- |
| Hacker News Search API (Algolia) | `hn_story_mentions` | Public API, no key required |
| Wikimedia Pageviews API | `wikipedia_en_pageviews` | Public API; a descriptive User-Agent is required |
| GitHub REST API | `github_stars_total` | Public API; 60 requests/hour unauthenticated |
| Hugging Face Hub API | `hf_model_downloads_30d` | Public API |
| Company official pages | `usd_pricing_published` | The company's own site |

We do not use sources whose terms forbid scraping or redistribution (for example Artificial Analysis, Similarweb, Sensor Tower, X, Reddit's official API). We do not use undocumented endpoints for published data.

### 5. Snapshot, archive and `as_of`

- Every fetch is archived: the raw response body is written to `raw/<run_id>/<company>__<metric>__<n>.<ext>` with a `.sha256` sidecar file.
- `manifest.json` records, for each fetch: company, metric, request URL, effective URL, HTTP status, duration in milliseconds, byte size, SHA-256, UTC fetch time and the archive path.
- `as_of` in `data.csv` is the UTC time of that row's fetch. A number is only valid together with its `as_of` and `source_url`.
- Where a source has no history endpoint, our own archive is the only way to re-check a past value, so the archive is published with the issue.
- Every issue archives the raw responses and their SHA-256, and verification of a published value relies on that archive. A later recomputation that disagrees with the archive is recorded in the errata; the archive is what was measured at `as_of`.

### 6. Missing values, estimates and confidence

`value` is empty when no source exists for that company and metric. Confidence is assigned by this precedence, highest priority first:

1. `na` — no source exists for this company and metric (empty value), or the article does not exist.
2. `low` — the entity mapping is ambiguous or unverified, the response was truncated (including a sub-window capped at 1000 hits), the fetch failed, or the definition does not fit the entity (for example a common-word or narrow alias).
3. `estimate` — the value is a proxy or a rolling window that cannot be pinned to the calendar month (all `hf_model_downloads_30d` rows).
4. `medium` — the mapping needed resolution (renamed org, resolved article title, user account instead of organisation, an organisation that covers only part of the company) but the data itself is complete.
5. `high` — documented source, unambiguous mapping, complete response.

### 7. Recomputation rules and tolerances

A third party can recompute any row from its `source_url` and this section.

The recomputation check that gates an issue covers all five metrics. For `hn_story_mentions` the recomputation must apply the method in 3.1 (client-side alias match on title and URL, de-duplicated IDs), not the server's `nbHits`.

| Metric | Tolerance when recomputed later |
| --- | --- |
| `hn_story_mentions` | exact. If a later recomputation differs, the archived ID list and its SHA-256 are authoritative and the difference is recorded in the errata. |
| `wikipedia_en_pageviews` | exact, allowing ±1% for late revisions |
| `github_stars_total` | the recomputed value must not be lower than the stored value and must be within +10% (stars only grow) |
| `hf_model_downloads_30d` | within ±20%, because the rolling window moves every day |
| `usd_pricing_published` | same enum value; a changed page is an errata candidate, not a failure |

### 8. Limitations and known biases

- Hacker News and English Wikipedia measure attention among a specific audience, not customers, revenue or retention.
- The Hacker News count is sparse: in the 2026-11 window 9 of 20 aliases are 0, so it separates companies poorly and should be read as one column among five.
- GitHub stars and Hugging Face downloads measure developer interest, not end-user adoption. Downloads include automated pulls.
- Application-layer companies without an open-source footprint have `na` for `github_stars_total` and `hf_model_downloads_30d`; v0 therefore says little about them beyond attention metrics.
- `usd_pricing_published` is a documentation check, not an availability check.
- A single alias per company undercounts mentions that use a different spelling and overcounts homonyms; affected rows are marked `low`.
- No metric here is audited against company-reported figures.

### 9. Versioning, changelog and errata

- Each issue has an immutable URL: `/index/2026-11/`; `/index/latest/` redirects to the newest issue.
- Metric definitions are frozen for an issue. Any change to a definition, alias, mapping or source is recorded in `/index/changelog/` with the issue number and date.
- Errors are corrected in `/index/errata/` with the original value, the corrected value, the date and the reason. Published issues are not silently rewritten.
- Licence: CC BY 4.0 (for example CC BY 4.0). Upstream sources keep their own terms and are credited in every row through `source_url`.

[← Issue 2026-11](https://chinargzn.com/index/2026-11/)

---

Rendered page: <https://chinargzn.com/index/methodology/>
