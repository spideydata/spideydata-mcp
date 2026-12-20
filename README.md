# SpideyData MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-spideydata-spideydata-mcp-2d4ae343/badge.svg)](https://www.tensorblock.co/mcp/servers/github-spideydata-spideydata-mcp-2d4ae343)

**Give your AI agent live web, search, SEO, social and maps data through one hosted MCP endpoint.**

The [SpideyData](https://kieapi.com) MCP server is a hosted **Streamable HTTP** server at `https://kieapi.com/mcp`. It exposes just two tools, `find_capabilities` and `call_capability`, which together unlock **111 public API capabilities** across web fetching and crawling, browser rendering, SERP and keyword research, SEO and traffic intelligence, social media (Reddit, YouTube and more) and Google Maps. There is nothing to install or host: point any MCP client that supports Streamable HTTP and custom headers at the endpoint and authenticate with a SpideyData Team API key.

- 🔌 **One endpoint:** `https://kieapi.com/mcp` (Streamable HTTP)
- 🔑 **Auth:** `Authorization: Bearer <YOUR_API_KEY>` (a SpideyData Team API key)
- 🧰 **2 tools → 111 capabilities**, discovered on demand so your agent's context stays small
- 📦 **Registry name:** `io.github.spideydata/spideydata-mcp`

Links: [Website](https://kieapi.com) · [MCP setup guide](https://kieapi.com/api-docs/mcp) · [MCP product page](https://kieapi.com/product/mcp) · [Agent Skills](https://github.com/spideydata/spideydata-skills)

## How it works

| Tool | What it does |
| --- | --- |
| `find_capabilities` | Discovers data operations. Supply a `platform`, English `action` keywords and/or a `url`, or an exact `capability_id`. Returns matching operations with their ID, platform, summary, HTTP method, route, `parameters` and `body_schema`. |
| `call_capability` | Executes one discovered operation by `capability_id`. Pass path variables in `path`, filters in `query`, JSON fields in `body`, and the API idempotency key as `idempotency_key` when applicable. |

A typical session:

1. Call `find_capabilities` to locate the right operation, for example with `{"platform": "Reddit", "action": "search"}` or `{"capability_id": "redditPublicSearch"}`.
2. Build the request from the returned `parameters` and `body_schema`.
3. Call `call_capability` with the `capability_id` and those inputs, then read the result.

`call_capability` runs the operation through the public API using your Team's permissions, quotas and pricing. The connection check in the setup guide (looking up `redditPublicSearch`) is free. For asynchronous jobs, keep the returned job ID and poll it with the matching status operation.

## Get an API key

1. Sign in to [SpideyData](https://kieapi.com) and select the Team whose tools and Credits you want to use.
2. A Team administrator can open **Settings → API Keys** and choose **Generate key**.
3. Copy the full key and store it in your client's secret store or an environment variable such as `SPIDEYDATA_TEAM_KEY`. Never paste the key into chat or commit it to a project file.

Requests sent from a browser origin are rejected; use a native MCP client.

## Quick start

All snippets use the Team API key. Replace `<YOUR_API_KEY>` only where a client cannot read the key from a secret prompt or environment variable.

### Codex CLI

Set `SPIDEYDATA_TEAM_KEY` to your key in the environment where you launch Codex, register the server, then start a new session:

```sh
codex mcp add spideydata --url https://kieapi.com/mcp --bearer-token-env-var SPIDEYDATA_TEAM_KEY
```

### VS Code

Add this to `.vscode/mcp.json` (merge with existing `servers` or `inputs` entries). Start the server and enter just the key when prompted:

```json
{
  "servers": {
    "spideydata": {
      "type": "http",
      "url": "https://kieapi.com/mcp",
      "headers": {
        "Authorization": "Bearer ${input:spideydata-key}"
      }
    }
  },
  "inputs": [
    {
      "type": "promptString",
      "id": "spideydata-key",
      "description": "SpideyData Team API key",
      "password": true
    }
  ]
}
```

### Cursor

Add this to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project). The key is read from the `SPIDEYDATA_TEAM_KEY` environment variable:

```json
{
  "mcpServers": {
    "spideydata": {
      "url": "https://kieapi.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:SPIDEYDATA_TEAM_KEY}"
      }
    }
  }
}
```

### Claude Code

```sh
claude mcp add --transport http spideydata https://kieapi.com/mcp \
  --header "Authorization: Bearer <YOUR_API_KEY>"
```

Or add it to the project's `.mcp.json`:

```json
{
  "mcpServers": {
    "spideydata": {
      "type": "http",
      "url": "https://kieapi.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_API_KEY>"
      }
    }
  }
}
```

Keep `.mcp.json` out of version control if it contains your key.

### Claude Desktop

Claude Desktop connects to remote MCP servers through custom connectors:

1. Open the [connectors page](https://claude.ai/settings/connectors), click **+ Add**, then **Add custom connector**.
2. Enter the URL `https://kieapi.com/mcp`.
3. Under **Sign-in method**, choose **API key**, set **Send as** to **Authorization: Bearer**, and paste your Team API key.
4. Click **Add**, then enable the connector in a conversation.

### Windsurf

Open Cascade's MCP config (`mcp_config.json`) and add:

```json
{
  "mcpServers": {
    "spideydata": {
      "serverUrl": "https://kieapi.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:SPIDEYDATA_TEAM_KEY}"
      }
    }
  }
}
```

For full, up-to-date instructions, see the [MCP setup guide](https://kieapi.com/api-docs/mcp).

## Verify the connection

Look for `find_capabilities` and `call_capability` in your client's tool list, then ask your assistant to use `find_capabilities` with `platform="Reddit"` and `action="search"`. The results should include `redditPublicSearch` (`GET /v1/reddit/search`). This lookup is free.

If authentication fails, check the `Authorization: Bearer` header and confirm the key is active for your Team.

## Capabilities

The 111 capabilities below are grouped by area. Use `find_capabilities` to get each operation's current inputs and details.

### Web Fetch, Crawl & Browser

| Area | Capabilities |
| --- | --- |
| Fetch | `fetchPage`, `fetchWechatArticle` |
| Extract | `extractStructuredData` |
| Browser | `browserScrapePage` |
| Crawl | `createCrawl`, `getCrawlStatus`, `listCrawlResults`, `listCrawlItems` |
| Runs & artifacts | `listRuns`, `getRun`, `getWebDataRunBilling`, `getRunArtifact` |

### SERP & Keyword Research

| Area | Capabilities |
| --- | --- |
| Google SERP | `searchSerpGoogleOrganic`, `searchSerpGoogleNews`, `searchSerpGoogleImages`, `createSerpGoogleOrganicTask`, `createSerpGoogleNewsTask`, `createSerpGoogleImagesTask`, `getSerpTask` |
| Other search engines | `searchSerpBingOrganic`, `searchSerpYahooOrganic`, `searchSerpDuckDuckGoOrganic`, `searchSerpBaiduOrganic`, `searchSerpEcosiaOrganic` |
| Google Trends | `createGoogleTrendsRelatedQueriesJob`, `getGoogleTrendsJob` |
| Google Ads Keyword Planner | `getGoogleAdsKeywordIdeas` |
| SEO API keywords | `seoapi_keywords_suggestions_seoapi_keywords_suggestions_post`, `seoapi_keywords_ideas_seoapi_keywords_ideas_post`, `seoapi_keywords_related_seoapi_keywords_related_post`, `seoapi_keywords_overview_seoapi_keywords_overview_post`, `seoapi_keywords_search_volume_seoapi_keywords_search_volume_post`, `seoapi_keywords_ads_ideas_seoapi_keywords_ads_ideas_post` |

### SEO & Traffic Intelligence

| Area | Capabilities |
| --- | --- |
| SEO API SERP & competitors | `seoapi_serp_search_seoapi_serp_search_post`, `seoapi_competitors_serp_seoapi_competitors_serp_post` |
| Backlinks | `seoapi_backlinks_summary_v1_seoapi_backlinks_summary_post`, `seoapi_backlinks_list_v1_seoapi_backlinks_list_post`, `seoapi_backlinks_referring_domains_v1_seoapi_backlinks_referring_domains_post`, `seoapi_backlinks_pages_summary_v1_seoapi_backlinks_pages_summary_post`, `seoapi_backlinks_history_v1_seoapi_backlinks_history_post` |
| Brand mentions | `seoapi_mentions_search_v1_seoapi_mentions_search_post`, `seoapi_mentions_metrics_v1_seoapi_mentions_metrics_post`, `seoapi_mentions_top_pages_v1_seoapi_mentions_top_pages_post`, `seoapi_mentions_cross_metrics_v1_seoapi_mentions_cross_metrics_post` |
| AI model answers | `seoapi_llm_chatgpt_responses_v1_seoapi_llm_chatgpt_responses_post`, `seoapi_llm_claude_responses_v1_seoapi_llm_claude_responses_post`, `seoapi_llm_gemini_responses_v1_seoapi_llm_gemini_responses_post`, `public_models_v1_seoapi_llm__platform__models_get` |
| SEO API metadata | `public_capabilities_seoapi_capabilities_get`, `public_locations_seoapi_locations_get`, `public_request_seoapi_requests__request_id__get` |
| Semrush | `semrush_organic_positions_public_v1_semrush_organic_positions_post`, `semrush_top_pages_public_v1_semrush_top_pages_post`, `semrush_keyword_overview_public_v1_semrush_keyword_overview_post`, `semrush_keyword_ideas_public_v1_semrush_keyword_ideas_post`, `semrush_serp_public_v1_semrush_serp_post`, `semrush_keyword_content_public_v1_semrush_keyword_content_post` |
| Similarweb | `similarweb_overview_public_v1_similarweb_overview_post`, `similarweb_engagement_public_v1_similarweb_engagement_post`, `similarweb_traffic_comparison_public_v1_similarweb_traffic_comparison_post`, `similarweb_traffic_sources_public_v1_similarweb_traffic_sources_post`, `similarweb_search_keywords_public_v1_similarweb_search_keywords_post`, `similarweb_referrals_public_v1_similarweb_referrals_post`, `similarweb_advertising_public_v1_similarweb_advertising_post`, `similarweb_similar_sites_public_v1_similarweb_similar_sites_post` |

### Social Media

| Area | Capabilities |
| --- | --- |
| Reddit search | `redditPublicSearch`, `redditPublicSearchComments`, `redditPublicSearchCommentsDeep`, `redditPublicSearchMedia`, `redditPublicSearchUsers`, `redditPublicSearchCommunities`, `redditPublicTypeahead` |
| Reddit posts & comments | `redditPublicPosts`, `redditPublicPost`, `redditPublicPostComments`, `redditPublicPostPathComments`, `redditPublicPostCommentsExpanded`, `redditPublicComments`, `redditPublicSubComments`, `redditPublicComment`, `redditPublicById`, `redditPublicPostDuplicates`, `redditPublicPostVisibility`, `redditPublicCommentsVerify`, `redditPublicFeed`, `createRedditCommentJob`, `getRedditCommentJob` |
| Subreddits | `redditPublicSubTop`, `redditPublicSubAbout`, `redditPublicSubRules`, `redditPublicSubCanPost`, `redditPublicSubFlairs`, `redditPublicSubModerators`, `redditPublicSubWikiIndex`, `redditPublicSubWiki`, `redditPublicSubredditsPopular`, `redditPublicSubredditsNew`, `redditPublicSubredditsDefault`, `redditPublicSubredditsBatch` |
| Reddit ads | `redditPublicPoliticalAds` |
| YouTube | `listYoutubeVideoSubtitles`, `createYoutubeSubtitleJob`, `listYoutubeVideoComments`, `createYoutubeCommentJob`, `createYoutubeDownloadJob`, `getYoutubeMediaJob`, `listYoutubeMediaJobArtifacts`, `getYoutubeMediaJobArtifactContent` |
| BlackHatWorld | `searchBlackHatWorld` |

### Maps & Local

| Area | Capabilities |
| --- | --- |
| Google Maps | `searchGoogleMaps`, `getGoogleMapsPlaceDetails` |

Some capabilities are in beta or early access and may be unavailable at times. Check the [API reference](https://kieapi.com/api-docs/mcp) for current availability and pricing.

## Agent Skills

Pair the MCP server with [SpideyData Agent Skills](https://github.com/spideydata/spideydata-skills), 65 ready-made workflows for research, SEO, social media, campaigns and local business tasks, also available at [kieapi.com/skills](https://kieapi.com/skills).

```sh
npx skills add spideydata/spideydata-skills
```

## Registry metadata

[`server.json`](server.json) describes this remote server for the [Official MCP Registry](https://registry.modelcontextprotocol.io/) under the name `io.github.spideydata/spideydata-mcp`.

## Free Online Tools

SpideyData also offers [free online tools](https://kieapi.com/tools) that run in the browser, with no installation required:

- [LLMs.txt Generator](https://kieapi.com/tools/llms-txt-generator) - build, preview and validate an llms.txt file
- [Free SERP Checker](https://kieapi.com/tools/free-serp-checker) - see the top 10 Google organic results for a keyword, no login
- [Schema Markup Validator](https://kieapi.com/tools/schema-markup-validator) - check JSON-LD or HTML for structured data errors and fixes
- [CSV to JSON Converter](https://kieapi.com/tools/csv-to-json) - convert CSV or TSV to JSON while preserving IDs as text
- [Reddit Scraper](https://kieapi.com/tools/reddit-scraper) - list subreddit posts, export comments to CSV, or search Reddit
- [YouTube Transcript](https://kieapi.com/tools/youtube-transcript) - get a public video's transcript and download it as TXT, SRT or VTT

## License

[MIT](LICENSE) © 2026 SpideyData
