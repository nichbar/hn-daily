# AGENTS.md

This is a Hacker News daily digest project built with Python 3.10+, crawl4ai, and httpx.

## Commands

```bash
# Install dependencies
pip install -r requirements.txt
python -m playwright install chromium

# Run the fetcher
python -m hn_daily

# Run tests
python -m pytest tests/ -v

# Build the Hugo site (version pinned in .github/workflows/deploy.yml)
hugo -s site

# Generate the daily digest with Pi agent
pi --provider anthropic --model deepseek-v4-flash --thinking high --no-session \
  --prompt-template .pi/prompts/daily.md \
  --skill .pi/skills/chinese-writing \
  --skill .pi/skills/english-writing \
  -p "/daily"
```

## Project Structure

- `hn_daily/cli.py` - CLI entry point with argparse (`--date`, `--limit`, `--output`)
- `hn_daily/models.py` - Story, Comment, CrawlResult dataclasses
- `hn_daily/services/` - Service layer:
  - `story_service.py` - Fetch stories from hn.algolia.com API
  - `comment_service.py` - Fetch comments recursively (max depth=2)
  - `crawler_service.py` - crawl4ai integration with retry logic
  - `storage_service.py` - Save to markdown, filename sanitization

## Key Design Notes

- The Algolia HN API doesn't support `sortBy` parameter - stories are returned by relevance by default
- crawl4ai requires Playwright browsers to be installed
- Failed crawls don't abort the batch - each story is processed independently
- Output files use `YYYYMMDD` in filename to avoid collisions
- `daily/` stores the final daily digest posts as `daily/YYYY/MM/YYYY-MM-DD.md` (Chinese) and `daily/YYYY/MM/YYYY-MM-DD.en.md` (English) for the Hugo site
- `.pi/prompts/daily.md` is the Pi agent prompt used by the scheduled daily digest workflow
- The Hugo site detects the browser language on first visit and remembers the choice in `localStorage`
- `site/` is the Hugo site. The `hugo-theme-terminal` theme is vendored into `site/themes/` (not a submodule); project overrides live in `site/layouts/partials/` and shadow the theme's partials
- Hugo is pinned to an exact version in `.github/workflows/deploy.yml`; bump it there and re-verify with `hugo -s site`
- Hugo 0.158+ renamed language config keys: use `languages.<lang>.label` / `.locale` in `site/hugo.toml` and `.Language.Label` in templates (`languageName`/`languageCode`/`.Language.LanguageName` are hard errors)

## Testing

Unit tests use `respx` for HTTP mocking:

- `tests/test_models.py` - Data model tests
- `tests/test_storage_service.py` - Storage and formatting tests
- `tests/test_story_service.py` - API integration tests with mocked responses
