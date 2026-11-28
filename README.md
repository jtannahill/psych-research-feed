# ShopePsych research feed

Public, keyless JSON feed of recent peer-reviewed and official-agency research relevant to [ShopePsych.com](https://shopepsych.com), a New York psychiatric practice.

**Feed URL (no API key):** https://raw.githubusercontent.com/jtannahill/shopepsych-research-feed/main/feed.json

Refreshed hourly (and on demand). The file is only committed when the item list changes.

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

`updated` is an ISO 8601 timestamp in America/New_York. Items are newest first and are deduplicated by DOI or URL. The feed is public research only (journals, NIH, CDC, WHO, and similar). It does not include social-media content.
