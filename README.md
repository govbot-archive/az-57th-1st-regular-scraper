# Arizona legislature: 57th Legislature - First Regular Session, raw scrape (archived)

**Archived. Nothing runs here.** This repo holds the raw output of the one OpenStates scrape of this finished
session, run on 2026-12-05 after the session had ended. It is not the data most people want:
**for the bills, votes and text, use [`govbot-archive/az-57th-1st-regular`](https://github.com/govbot-archive/az-57th-1st-regular)**, which was formatted from this scrape.
Its README lists what is missing; its [PROVENANCE.md](https://github.com/govbot-archive/az-57th-1st-regular/blob/HEAD/PROVENANCE.md) says how the
scrape was run, formatted and checked.

## What this repo is
- The scrape: run [47563068542](https://github.com/govbot-archive/az-57th-1st-regular-scraper/actions/runs/47563068542), 2026-12-05, on a GitHub-hosted runner through Govbot's proxy: OpenStates' `az` scraper, `bills`. Its output is commit [`01aad0ac`](https://github.com/govbot-archive/az-57th-1st-regular-scraper/tree/01aad0ac748711fd328343f8c86f0f1faaea8291); nothing was scraped after it.
- It was `govbot-openstates-scrapers/az-57th-1st-regular-scraper` until 2026-12-07, when it moved here with the data repo.
  Its workflows were removed before the move; they stay in the git history.
- Kept as the source the data repo was built from, so the formatting can be checked or redone.

## Layout
- `_data/az/`: the scraper's JSON files, as OpenStates wrote them (one file per bill, vote event and so on).
- `.windycivi/`: the pipeline's own bookkeeping from the scrape (warning history).

Part of [Govbot](https://github.com/chihacknight/govbot) (Chi Hack Night).
