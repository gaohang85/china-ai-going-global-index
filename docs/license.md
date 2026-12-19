
# China AI Going Global Index - licence and sources

### Licence of this index

The data files and the pages of the China AI Going Global Index are published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: "China AI Going Global Index, issue 2026-11, chinargzn.com", with a link to the issue page.

### Upstream sources and their terms

Every row of `data.csv` names its own source in `source_url`. The upstream sources keep their own terms; this index does not relicense them.

| Source | Used for | Terms |
| --- | --- | --- |
| Hacker News Search API (Algolia) | `hn_story_mentions` | Public API, no key required; the archived responses are copies of what the API returned at `as_of` |
| Wikimedia Pageviews API | `wikipedia_en_pageviews` | Public API; a descriptive User-Agent is required; pageview data is published by the Wikimedia Foundation under its own terms |
| GitHub REST API | `github_stars_total` | Public API; 60 requests per hour unauthenticated; repository metadata belongs to its owners |
| Hugging Face Hub API | `hf_model_downloads_30d` | Public API; model metadata belongs to its owners |
| Official company pages | `usd_pricing_published` | The company's own site; the archived HTML is kept only as the record of what was fetched |

### chinaairecord.com

Issue 2026-11 does **not** use any data from chinaairecord.com, so no row of this issue carries a chinaairecord attribution. The condition set for reuse of that data stands for any future issue: per-row attribution, an archived snapshot with its SHA-256, and only derived facts that were checked. The archive of this issue follows the same rules for its own sources.

### Archive

`raw/<run_id>/` holds the response bodies that the values were computed from, each with a `.sha256` sidecar. `manifest.json` records the URL, the status code, the duration, the byte size, the SHA-256, the UTC fetch time and the archive path of every fetch. The Hacker News rows additionally archive the sorted story ID list and its SHA-256, because the upstream search API has no history endpoint and the archive is the only way to re-check a past value.

[← Issue 2026-11](https://chinargzn.com/index/2026-11/)

---

Rendered page: <https://chinargzn.com/index/license/>
