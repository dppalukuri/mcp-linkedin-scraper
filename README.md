# LinkedIn Scraper MCP Server

> **Source code lives in the main repo: [BlackHole/mcp-servers/linkedin](https://github.com/dppalukuri/BlackHole/tree/main/mcp-servers/linkedin)**
>
> This repo exists for discoverability. All code, issues, and PRs go to the main repo.

---

Extract profiles, job postings, and company data from LinkedIn for AI agents. Session-based authentication with persistent cookies -- log in once, scrape headlessly.

**Free alternative to Proxycurl ($50/mo), PhantomBuster ($69/mo), and Snov.io ($39/mo).**

## Why This Tool?

| Feature | This Tool | Proxycurl | PhantomBuster | Snov.io |
|---------|-----------|-----------|---------------|---------|
| Free to use | Yes | $49/mo | $69/mo | $39/mo |
| MCP server (for AI agents) | Yes | No | No | No |
| Profile scraping | Yes | Yes | Yes | Yes |
| Job search | Yes | No | Yes | No |
| Company pages | Yes | Yes | Yes | Partial |
| People search | Yes | No | Yes | Yes |
| No API key needed | Yes | No | No | No |
| Works without login (jobs) | Yes | N/A | No | N/A |

## Quick Start

```bash
git clone https://github.com/dppalukuri/BlackHole.git
cd BlackHole/mcp-servers/linkedin
pip install -r requirements.txt
playwright install chromium
python server.py
```

Add to Claude Desktop / Cursor config:

```json
{
  "mcpServers": {
    "linkedin": {
      "command": "python",
      "args": ["/path/to/BlackHole/mcp-servers/linkedin/server.py"]
    }
  }
}
```

## Tools

| Tool | Login Required | Description |
|------|---------------|-------------|
| `login` | N/A | Open browser for manual LinkedIn login |
| `search_jobs` | No | Search job postings with filters |
| `get_company` | No | Get company page data |
| `get_profile` | Partial | Full profile needs login |
| `search_people` | Yes | Search for people by keywords/filters |

## Use Cases

- **Recruiting**: Search for candidates by skills, location, company
- **Sales prospecting**: Find decision-makers at target companies
- **Job hunting**: Monitor job postings with specific filters
- **Competitive intelligence**: Track competitor company pages

## Part of the BlackHole MCP Suite

| Server | Description |
|--------|-------------|
| **[Google Maps Extractor](https://github.com/dppalukuri/BlackHole/tree/main/mcp-servers/google-maps)** | Lead gen with email enrichment |
| **[SERP Scraper](https://github.com/dppalukuri/BlackHole/tree/main/mcp-servers/serp-scraper)** | Google & Bing search results extraction |
| **[LinkedIn Scraper](https://github.com/dppalukuri/BlackHole/tree/main/mcp-servers/linkedin)** | Profiles, jobs, companies (this one) |
| **[CAPTCHA Solver](https://github.com/dppalukuri/BlackHole/tree/main/mcp-servers/captcha-solver)** | Free CAPTCHA solving for AI agents |
| **[UAE Real Estate](https://github.com/dppalukuri/BlackHole/tree/main/mcp-servers/uae-realestate)** | Property search across UAE platforms |

## License

MIT
