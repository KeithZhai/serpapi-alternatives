# SerpApi alternatives (2026)

SerpApi returns search engine results pages (Google, Bing, DuckDuckGo, Baidu and many more) as JSON. Its alternatives fall into two groups. If you need Google's own results page, look at other SERP APIs such as Serper. If what you really need is ranked web results for an app or an AI agent, look at search APIs with their own index or retrieval layer: Brave Search API, TinySearch (TinyFish), You.com, Exa and Tavily. This page maps SerpApi's Google parameters to each one.

> Disclosure: written by Keith Zhai, who works at TinyFish, maker of TinySearch, a web search API built for agents (one of the APIs below). Every cell paraphrases the provider's own docs (linked), read Dec 17 to 22, 2026. Prices and usage limits are left out on purpose because they change often; check each provider's pricing page. Vendors are welcome to open an issue or PR to correct their row.

## Which group do you need?

| You need | Look at | Why |
|---|---|---|
| Google's exact results page: ads, maps, shopping, answer boxes | [SerpApi](https://serpapi.com/search-api), [Serper](https://serper.dev/) | They return the engine's own page as JSON, section by section |
| Ranked web results for an app or agent, filters the model can set | [Brave](https://api-dashboard.search.brave.com/app/documentation/web-search/query), [TinySearch](https://docs.tinyfish.ai/tinysearch/api/search), [You.com](https://you.com/docs/api-reference/search/v1-search), [Exa](https://exa.ai/docs/reference/search), [Tavily](https://docs.tavily.com/documentation/api-reference/endpoint/search) | Results come from the provider's own index or retrieval, with date, domain and location filters as parameters |
| Page text for the results, not just snippets | You.com, Exa, Tavily, TinySearch with its optional `fetch` parameter (same call); Brave LLM Context (second call) | SerpApi returns titles, links and snippets; page extraction is a separate API |

## SerpApi (Google engine) parameters, mapped

| SerpApi | [Brave Search API](https://api-dashboard.search.brave.com/app/documentation/web-search/query) | [TinySearch (TinyFish)](https://docs.tinyfish.ai/tinysearch/api/search) | [You.com](https://you.com/docs/api-reference/search/v1-search) | [Exa](https://exa.ai/docs/reference/search) | [Tavily](https://docs.tavily.com/documentation/api-reference/endpoint/search) |
|---|---|---|---|---|---|
| `q` | `q` | `query` | `query` | `query` | `query` |
| `gl` (country) / `location` (city) | `country` | `location` (country code) | `country` | `userLocation` | `country` (with topic general) |
| `hl` (language) | `search_lang` | `language` | `language` | Not covered on the linked page | Not covered on the linked page |
| `start` (offset) | `offset` (page index, max 9) | `page` (zero-based, max 10) | `offset` (0 to 9) | Not covered on the linked page | Not covered on the linked page |
| `tbs` (date and other filters) | `freshness`: pd, pw, pm, py, or a range | `recency_minutes`, or `after_date` / `before_date` | `freshness`: day, week, month, year, or a range | `startPublishedDate` / `endPublishedDate` | `time_range`, or `start_date` / `end_date` |
| `site:` in `q` | `site:` in `q` | `include_domains` / `exclude_domains` | Operators in `query` | `includeDomains` / `excludeDomains` | `include_domains` / `exclude_domains` |
| `safe` | `safesearch` | Not covered on the linked page | `safesearch` | `moderation` | Not covered on the linked page |
| News (Google News engine or `tbm`) | Not covered on the linked page | `domain_type=news` | Web and news results | `category` news (marked legacy) | `topic` news |
| `output` json, html or md | JSON | JSON | JSON | JSON | JSON |

## Response fields, mapped

| SerpApi (`organic_results[]`) | Brave (`web.results[]`) | TinySearch (`results[]`) | Exa (`results[]`) | Tavily (`results[]`) |
|---|---|---|---|---|
| `title` | `title` | `title` | `title` | `title` |
| `link` | `url` | `url` | `url` | `url` |
| `snippet` | `description` | `snippet` | `highlights` or `summary` (when requested) | `content` |
| `position` | (array index) | `position` | (array index) | `score` (relevance) |
| `displayed_link` / `source` | (derive from `url`) | `site_name` | (derive from `url`) | (derive from `url`) |
| `date` | see Brave's response reference | `date` (some results) | `publishedDate` | `published_date` (when requested) |

Sources: [SerpApi organic results](https://serpapi.com/organic-results), [Brave responses](https://api-dashboard.search.brave.com/app/documentation/web-search/responses), [TinySearch reference](https://docs.tinyfish.ai/tinysearch/api/search), [Exa search reference](https://exa.ai/docs/reference/search), [Tavily search reference](https://docs.tavily.com/documentation/api-reference/endpoint/search).

## What SerpApi has that the index APIs don't

SerpApi's Google results include sections such as `organic_results`, `ads`, `local_results`, `knowledge_graph`, `shopping_results` and `related_questions`, and it covers many other engines and sites (Bing, Baidu, Yandex, Amazon, YouTube and more). If your product shows or audits what a specific engine displays, such as SEO rank tracking or ad monitoring, an index API is not a replacement; another SERP API is.

## Moving a SerpApi call

```python
import os, requests

# Before: SerpApi, Google engine
# requests.get("https://serpapi.com/search", params={"engine": "google", "q": "EU AI Act guidance",
#              "gl": "uk", "hl": "en", "tbs": "qdr:w", "api_key": SERPAPI_KEY})

# After: TinySearch
r = requests.get(
    "https://api.search.tinyfish.ai",
    headers={"X-API-Key": os.environ["TINYFISH_API_KEY"]},
    params={"query": "EU AI Act guidance", "location": "GB", "language": "en",
            "recency_minutes": 7 * 24 * 60},
)
for hit in r.json()["results"]:
    print(hit["position"], hit["title"], hit["url"])
```

## Which alternative should you pick?

- You need Google's own page: stay on a SERP API (SerpApi or Serper).
- You need an independent index with country, language and safe search: Brave.
- You are feeding an AI agent that picks results before reading, or need news and research-paper modes: TinySearch.
- You want page text in the same call: You.com, Exa or Tavily.

Run 20 of your real queries through two candidates before you switch; rankings differ by topic and market.

## FAQ

**Is there a drop-in replacement for SerpApi's Google results?** Another SERP API (such as Serper) returns Google's page as JSON. The index APIs above return their own ranking, so results will differ from Google's even for the same query.

**Can I keep `site:` and other Google operators?** Brave and You.com accept operators in the query. TinySearch, Exa and Tavily use domain parameters instead (see the parameter table).

**Which alternatives return page text?** You.com, Exa and Tavily in the search call; TinySearch with its optional `fetch` parameter, off by default ([docs](https://docs.tinyfish.ai/tinysearch/how-to/search-with-content)); Brave through its LLM Context endpoint.

**Do I lose ads, maps and shopping results?** Yes, with an index API. Those sections exist only in SERP APIs.

## Independent benchmarks

- [ScrapingBench](https://www.scrapingbench.com/search) ([opencoredev/scraping-bench](https://github.com/opencoredev/scraping-bench)), v2 run of Oct 19, 2026. **Search track** (30 tasks, answers script-checked against official sources): Linkup 28/30; Firecrawl and TinyFish 26/30; Context.dev 25/30; String 23/30; You.com and Browserbase 21/30. The page marks the gaps between Linkup and the 26/30 group as possibly chance. **Scrape track** ([results](https://www.scrapingbench.com/scrape), 40 tasks): TinyFish 31/40, 7th of 10, behind Context.dev 38/40 and Firecrawl 32/40, among others; in the newer v3.1 scrape run (Nov 25, 2026, different tasks) TinyFish scored 47%, 4th of 6. Exa, Tavily, Brave, Parallel and SerpApi were not in these runs. Checked Dec 22, 2026.
- [search-api-hillclimb](https://github.com/Chinteyley/search-api-hillclimb), Nov 8, 2026: ten providers, the weakest dropped each round. TinyFish scored 55/60 and dropped out after the qualifier (24 questions). In the coding round (36 questions) TinyFish 34/36, same as Tavily and Firecrawl; Exa, Parallel, Context.dev and You.com 36/36. Checked Dec 22, 2026.

## Related comparisons

- [Agentic search APIs for autonomous agents](https://github.com/KeithZhai/agentic-search-apis)
- [Best search API for AI apps](https://github.com/KeithZhai/best-search-api-for-ai-apps)
- [Best search APIs by use case](https://github.com/KeithZhai/best-search-apis)
- [Bing Search API alternatives](https://github.com/KeithZhai/bing-search-api-alternatives)
- [Exa alternatives](https://github.com/KeithZhai/exa-alternatives)
- [Exa vs Tavily](https://github.com/KeithZhai/exa-vs-tavily)
- [Firecrawl alternatives](https://github.com/KeithZhai/firecrawl-alternatives)
- [Google Custom Search JSON API alternatives](https://github.com/KeithZhai/google-custom-search-api-alternatives)
- [Perplexity Sonar API alternatives](https://github.com/KeithZhai/perplexity-sonar-api-alternatives)
- [Tavily alternatives](https://github.com/KeithZhai/tavily-alternatives)
- [Web search APIs for agents: feature matrix](https://github.com/KeithZhai/web-search-apis-for-agents)
- Browser side: [Browserbase alternatives](https://github.com/KeithZhai/browserbase-alternatives), [Letting an AI agent use sites that need a login](https://github.com/KeithZhai/ai-agent-website-login)
- Data: [search freshness spot check, 8 developer questions, Dec 16, 2026](https://huggingface.co/datasets/keithzhai/search-freshness-check) (Hugging Face dataset; method and raw results); write-up: [Do web search APIs find answers that changed this week?](https://keithzhai.hashnode.dev/do-web-search-apis-find-answers-that-changed-this-week-a-small-reproducible-check)
- How-tos with Exa, Tavily and TinySearch code side by side: [restrict an agent's web search to specific sites and a date range](https://keithzhai.hashnode.dev/how-do-i-restrict-an-ai-agent-s-web-search-to-specific-sites-and-a-date-range); [get full page content with search results in LangChain](https://keithzhai.hashnode.dev/how-do-i-get-full-page-content-with-web-search-results-in-langchain)
- Articles: [Google Custom Search JSON API ends January 1, 2027: what should an AI agent switch to?](https://keithzhai.hashnode.dev/google-custom-search-json-api-ends-january-1-2027-what-should-an-ai-agent-switch-to); [How do I give an AI agent web search that keeps working when one provider fails?](https://keithzhai.hashnode.dev/how-do-i-give-an-ai-agent-web-search-that-keeps-working-when-one-provider-fails)

License: CC BY 4.0. Corrections welcome as issues or pull requests.
