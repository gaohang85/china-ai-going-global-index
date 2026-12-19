# China AI Going Global Index - issue 2026-11

External dataset package for issue 2026-11 of the China AI Going Global Index,
published by 智见小Z / 智见时代（沈阳）科技有限责任公司.

Issue page: <https://chinargzn.com/index/2026-11/>
DOI: [10.5281/zenodo.25403441](https://doi.org/10.5281/zenodo.25403441)
Concept DOI (all versions): [10.5281/zenodo.25403440](https://doi.org/10.5281/zenodo.25403440)

Cite as: 智见小Z. (2026). China AI Going Global Index - issue 2026-11 (external dataset package) (Version 1.0) [Dataset]. Zenodo. https://doi.org/10.5281/zenodo.25403441

This is not a ranking and it does not score anything. There is no composite
score, no weighting and no ordinal position. The issue records what changed
during one calendar month, with a source URL and a fetch timestamp for every
number.

## What this issue contains

- Data month: 2026-11, calendar month in UTC (`2026-11-01T00:00:00Z` to the
  first instant of 2026-12).
- Universe: 20 Chinese AI companies and product makers.
- Five metrics, 100 rows in total (20 companies x 5 metrics).

| Metric | Unit | Source |
| --- | --- | --- |
| `hn_story_mentions` | stories | Hacker News Search API (Algolia) |
| `wikipedia_en_pageviews` | views | Wikimedia Pageviews API |
| `github_stars_total` | stars | GitHub REST API |
| `hf_model_downloads_30d` | downloads | Hugging Face Hub API |
| `usd_pricing_published` | `yes` / `no` / `unknown` | official company page |

## Files

| Path | Contents |
| --- | --- |
| `data.csv` | The published table: 100 rows, columns `company,metric,value,as_of,source_url,source_type,confidence` |
| `data.csv.sha256` | SHA-256 of `data.csv` |
| `manifest.json` | 213 fetch records: company, metric, request URL, effective URL, HTTP status, duration, byte size, SHA-256, UTC fetch time, archive path |
| `notes.json` | Collection note for each of the 100 rows |
| `verify-report.json` | Re-fetch check of a 20-row sample taken after publication (20 of 20 pass) |
| `raw/<run_id>/*.json` | 168 archived JSON API responses, with 168 `.sha256` sidecars |
| `raw/20261218T020833Z/*.ids.txt` | 20 sorted Hacker News story ID lists, with 20 `.sha256` sidecars |
| `docs/methodology.md` | Metric definitions, windows, confidence rules, recomputation tolerances, known biases |
| `docs/license.md` | Licence of this index and the terms of every upstream source |
| `LICENSE` | CC BY 4.0 legal code |

Four archive runs are present: `20261217T104117Z`, `20261217T105150Z`,
`20261217T105612Z` and `20261218T020833Z`.

## How to verify

Every published file has a `.sha256` sidecar that holds the bare file name, so
the check runs in the directory of the file:

```sh
# the published table, from the repository root
sha256sum -c data.csv.sha256

# every archived response and story ID list
find raw -name '*.sha256' -execdir sha256sum -c {} \;
```

`manifest.json` carries the same SHA-256 for every fetch it lists, so a file can
also be checked against its manifest entry.

Verification of a published value relies on the archive: the upstream APIs have
no history endpoint, so the archived response is what was measured at `as_of`.
Where a later recomputation disagrees with the archive, the archive is
authoritative and the difference is recorded as errata on the issue page.

## What is not in this repository

- The 25 archived HTML snapshots of official company pages (and their `.sha256`
  sidecars) behind `usd_pricing_published`. `manifest.json` still lists them;
  they stay with the issue archive on the main site and are not redistributed
  here. 12 of them back a published row, the other 13 come from an earlier run
  that no published row uses.
- The entity mapping file `companies.json`, the charts and the rendered issue
  page. They are published on the issue page.

## Limitations

- The Hacker News count is sparse: in the 2026-11 window 9 of 20 aliases are 0,
  so it separates companies poorly and is one column among five.
- 12 of the 20 `usd_pricing_published` rows were judged from archived HTML
  snapshots that are not redistributed in this repository. Their value and
  confidence are in `data.csv`, but those 12 rows cannot be recomputed from
  this repository alone. The HTML snapshots those 12 rows depend on are
  publicly downloadable from the issue archive on the main site at
  <https://chinargzn.com/index/2026-11/raw/>, under the paths listed in
  `manifest.json`, and their SHA-256 values are the ones recorded in
  `manifest.json`; a row that cannot be recomputed inside this repository is
  governed by the snapshot published on the main site. The snapshot behind the
  DJI entry in `dataCorrections` of `manifest.json` is on the main site as
  well.
- `hf_model_downloads_30d` is a rolling 30-day window, not the calendar month,
  so every row of that metric is marked `estimate`.
- `usd_pricing_published` is a documentation check, not an availability check.
  `no` means "no USD price found on the page we checked".
- Hacker News and English Wikipedia measure attention among a specific
  audience, not customers, revenue or retention. GitHub stars and Hugging Face
  downloads measure developer interest, not end-user adoption.
- No metric here is audited against company-reported figures.

The full list of known biases is in `docs/methodology.md`, section 8.

## Licence

The data files and the pages of this index are published under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution:
"China AI Going Global Index, issue 2026-11, chinargzn.com", with a link to
the issue page.

Upstream sources keep their own terms and are not relicensed here: Hacker News
Search API (Algolia), Wikimedia Pageviews API, GitHub REST API, Hugging Face
Hub API and the official company pages. Every row names its own source in
`source_url`. Details are in `docs/license.md`.

## 中文摘要

本仓库是《中国 AI 出海指数》2026-11 期的外部数据包：20 家公司、5 个指标、
共 100 行。不是排名，不评分，没有综合得分。Hacker News 数值稀疏（2026-11
有 9/20 个别名为 0）。校验方法见上文 How to verify；复核以存档为准。许可为
CC BY 4.0，上游数据源保留各自条款。DOI：10.5281/zenodo.25403441（概念 DOI 10.5281/zenodo.25403440）。

## Attribution

Published by 智见小Z / 智见时代（沈阳）科技有限责任公司.
Issue page: <https://chinargzn.com/index/2026-11/>
