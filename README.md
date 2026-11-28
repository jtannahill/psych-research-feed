**Feed URL (no API key):** https://raw.githubusercontent.com/jtannahill/psych-research-feed/main/feed.json

## Schema

```json
{
  "updated": "2026-11-28T14:52:57-05:00",
  "items": [
    {
      "title": "string",
      "summary": "1-2 sentence takeaway from the abstract (or a neutral title line if none)",
      "source": "journal or agency name",
      "url": "link to the original paper or agency page",
      "published": "ISO 8601 date (YYYY-MM-DD, or YYYY-MM when the day is not known)",
      "topic": "tag such as ADHD, Depression, or Perinatal Mental Health"
    }
  ]
}
```

`updated` is an ISO 8601 timestamp in America/New_York. Items are newest first and are deduplicated by DOI or URL.

## Adding sources

Tracked sources live in [`sources.json`](sources.json) (no secrets). The hourly runner loads the working copy at `/workspace/shopepsych-research/sources.json`; a copy is published here so you can see what is tracked.

Add sources with the helper CLI, which validates before saving:

```bash
# RSS / Atom feed (fetches the URL once and checks that it parses as a feed)
python3 /workspace/shopepsych-research/fetch_research.py --add-rss "APA Journals" "https://example.org/feed.xml"
python3 /workspace/shopepsych-research/fetch_research.py --add-rss "JAMA Psychiatry" "https://example.org/jama.rss" --type journal

# Topic / PubMed query (runs a PubMed count in the rolling 12-month window)
python3 /workspace/shopepsych-research/fetch_research.py --add-topic "Sleep" --pubmed "insomnia AND (depression OR anxiety) AND Review[pt]"
python3 /workspace/shopepsych-research/fetch_research.py --add-topic "Sleep" --pubmed "CBT insomnia" --openalex "CBT insomnia review" --keywords "insomnia|sleep disorder"

# HTML listing page or journal boost/allowlist
python3 /workspace/shopepsych-research/fetch_research.py --add-html "NIMH" "https://www.nimh.nih.gov/news/science-updates"
python3 /workspace/shopepsych-research/fetch_research.py --add-journal "World Psychiatry"
```

Or edit `sources.json` directly. A bad entry fails the run with a clear error and does **not** overwrite `feed.json` or the published file.

### `sources.json` fields

- **topics[]**: `name` (tag), `pubmed` (query string or list of queries), `openalex` (optional search string), `keywords` (regex used to tag papers; case-insensitive), `agency_keywords` (optional plain phrases for agency/news tagging).
- **rss_feeds[]**: `name`, `url`, `type` (`agency`, `journal`, or `other`).
- **html_pages[]**: `name`, `url`, optional `type` — used when a site has a public listing but no reliable RSS feed.
- **journals.boost**: journal-name fragments that raise a paper’s ranking (not a hard filter).
- **journals.allowlist**: if non-empty, only papers whose source name matches one of these fragments are kept (agency items are not filtered out).
- **pubmed_quality_filter** / **agency_keep**: optional advanced filters already filled in for this practice.
