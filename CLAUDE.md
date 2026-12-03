# CLAUDE.md - AI Assistant Context

## Project Overview

**Name**: Pour Over for Raindrop
**Author**: George Penston
**Type**: Open-source automation tool
**Repository**: https://github.com/penston-studio/pour-over-for-raindrop
**License**: MIT

A Node.js script that sends a beautifully formatted email digest of Raindrop.io bookmarks with optional article recommendations from NewsAPI. Runs automatically via GitHub Actions on a schedule.

## Quick Reference

### Commands
```bash
npm install          # Install dependencies
npm start                  # Run the script (follows the schedule)
FORCE_SEND=true npm start  # Send right away
```

### Key Files
| File | Purpose |
|------|---------|
| `pour-over.js` | Main script (under 500 lines) - orchestrates everything |
| `.github/workflows/digest.yml` | GitHub Actions automation |
| `.env` | Local credentials (gitignored) |
| `env.example` | Template for .env setup |

### Important Constants (in pour-over.js)
```javascript
MAX_ITEMS_TO_SHOW = 7          // Recent items in digest
ARCHIVE_FETCH_LIMIT = 100      // Archive items for tag analysis
TOP_TAGS_COUNT = 10            // Tags used for recommendations
RECOMMENDATIONS_COUNT = 5      // Recommendations per digest
MIN_ITEMS_THRESHOLD = 5        // Minimum items to send digest (skips if <=5)
MAX_RETRIES = 3                // API retry attempts
RETRY_DELAY_MS = 1000          // Initial retry delay (doubles each attempt)
```

## Architecture

### How It Works
1. **Validates environment** - Checks all required variables exist
2. **Fetches bookmarks** - Gets recent items from Read Later collection via Raindrop API
3. **Analyzes tags** - Weights tags from Read Later (3x) and Archive (1x) collections
4. **Filters tags** - Removes year tags (2024, 2025) to avoid trend-chasing
5. **Finds recommendations** - One NewsAPI search per top tag (optional, requires ARCHIVE_ID and NEWS_API_KEY)
6. **Filters listicles** - Rejects "Top X" and numbered tip lists
7. **Builds HTML email** - Creates responsive dark/light mode email
8. **Sends via SMTP** - Delivers through configurable SMTP provider (defaults to iCloud)

### Main Functions
| Function | Purpose |
|----------|---------|
| `validateEnv()` | Check required environment variables at startup |
| `shouldRunNow()` | Decide whether this scheduled slot should send |
| `retryWithBackoff()` | Exponential backoff wrapper (3 retries) |
| `getRaindropItems()` | Fetch bookmarks from Raindrop API |
| `fetchOneRecForTag()` | Pick one usable NewsAPI article for a tag |
| `getNewsRecommendations()` | Collect recommendations across top tags, one per site |
| `buildEmailHtml()` | Generate responsive HTML email |
| `sendEmail()` | Send via configurable SMTP |

### API Integrations
- **Raindrop.io API** - Fetches bookmarks from collections
- **NewsAPI** (optional) - Article recommendations based on top tags
- **SMTP** - Configurable provider (defaults to iCloud)

## Configuration

### Environment Variables

**Required:**
| Variable | Description |
|----------|-------------|
| `RAINDROP_TOKEN` | Raindrop.io API token |
| `COLLECTION_ID` | Read Later collection ID |
| `SMTP_USER` | SMTP email address |
| `SMTP_PASS` | App-specific password |
| `FROM_EMAIL` | Sender email address |
| `TO_EMAIL` | Recipient email address |

**Optional:**
| Variable | Description | Default |
|----------|-------------|---------|
| `ARCHIVE_ID` | Archive collection ID for tag analysis | None |
| `NEWS_API_KEY` | NewsAPI key for recommendations | None |
| `DIGEST_SCHEDULE` | `daily`, `weekly`, or day names e.g. `mon,wed,fri` | `weekly` |
| `DIGEST_TIME` | `morning`, `noon`, or `night` | `morning` |
| `SMTP_HOST` | SMTP server hostname | `smtp.mail.me.com` |
| `SMTP_PORT` | SMTP port | `587` |
| `SMTP_SECURE` | Use TLS (set `true` for port 465) | `false` |

## GitHub Actions

### Schedule
- **Workflow fires**: 3x daily at 03:00, 15:00, 19:00 UTC, one cron entry per slot
- **Late runs**: GitHub often starts runs late, so the script reads the entry that fired (`SCHEDULE_CRON`). Keep the entries separate
- **Actual send time**: Controlled by `DIGEST_SCHEDULE` + `DIGEST_TIME` secrets
- **Default**: Sunday at 15:00 UTC (`weekly` + `morning`)
- **Owner's copy**: the schedule is disabled on purpose (December 2026). Don't re-enable it unless asked
- **Manual trigger**: Available from Actions tab

### Secrets Required
All environment variables must be set as repository secrets in GitHub:
Settings > Secrets and variables > Actions

## Development Guidelines

### Code Style
- ES Modules (`import`/`export`)
- Async/await for all asynchronous operations
- Console logging with emoji prefixes for status
- Graceful error handling with retries

### Error Handling Philosophy
- **Retry on 5xx errors** - Server issues are transient
- **Retry on 429** - Rate limits pass with time
- **Fail fast on 4xx** - Client errors won't fix themselves
- **Graceful degradation** - Skip recommendations if NewsAPI fails, still send digest

### Testing Locally
```bash
# 1. Copy env template
cp env.example .env

# 2. Fill in credentials
# Edit .env with your values

# 3. Run and send right away
FORCE_SEND=true npm start
```

### Preview Email Without Sending
```javascript
// Temporarily modify pour-over.js:
import { writeFileSync } from 'fs';
writeFileSync('preview.html', html);
console.log('Preview saved to preview.html');
// Comment out: await sendEmail(html);
```

## Recommendation Strategy

### Tag Weighting
- Read Later tags: **3x weight** (current active interests)
- Archive tags: **1x weight** (historical interests)
- Year tags filtered out (2024, 2025, etc.)

### Content Preferences by Category (guidance, not enforced in code)
| Category | Prefer | Avoid |
|----------|--------|-------|
| Media (games, movies, books) | Thoughtful essays, cultural criticism, personal reflections | Industry news, revenue reports, "Top X" lists |
| Personal development | Research-backed analyses, first-person narratives | "X strategies", numbered tips, generic advice |
| Professional | Case studies, technical deep-dives, research papers | Trend forecasts, prediction pieces |

### Listicle Detection
Titles are rejected if they match:
- Start with "Top" or "Best"
- "5 Essential Tips" pattern
- "X Strategies/Ways/Things/Trends" pattern
- Number-plus-adjective titles such as "7 Proven ..." are rejected too

## File Structure

```
pour-over-for-raindrop/
├── .github/
│   └── workflows/
│       └── digest.yml        # GitHub Actions automation
├── .gitignore                # Ignores .env, node_modules
├── CLAUDE.md                 # This file - AI assistant context
├── CODE_OF_CONDUCT.md        # Contributor code of conduct
├── CONTRIBUTING.md           # Contribution guidelines
├── LICENSE                   # MIT License
├── README.md                 # Public documentation
├── SECURITY.md               # Security information
├── SETUP.md                  # Local development guide
├── TODO.md                   # Development roadmap
├── env.example               # Template for .env
├── package.json              # Dependencies
├── package-lock.json         # Locked versions
└── pour-over.js              # Main script
```

## Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| axios | ^1.6.8 | HTTP client for API calls |
| dayjs | ^1.11.10 | Date formatting |
| dotenv | ^16.3.1 | Environment variable loading |
| nodemailer | ^7.0.11 | Email sending via SMTP |

## Troubleshooting

### No Digest Sent
- Check there are more than 5 items in Read Later (MIN_ITEMS_THRESHOLD)
- Check the workflow is enabled in the Actions tab
- Verify COLLECTION_ID matches your collection
- Check GitHub Actions logs for errors

### Email Not Arriving
- Verify SMTP credentials
- Ensure using app-specific password (not regular iCloud password)
- Test locally with `FORCE_SEND=true npm start`

### Recommendations Not Appearing
- Script gracefully skips recommendations if NewsAPI fails
- Requires `ARCHIVE_ID` and `NEWS_API_KEY` (the `NEWSAPI_KEY` secret in GitHub Actions)
- Check key validity at https://newsapi.org

## Context for AI Assistants

When working on this project:

1. **Reliability over features** - Must work consistently every scheduled run
2. **Simplicity valued** - Avoid over-engineering; it's a single file by design
3. **Email quality matters** - Formatting is important for daily reading
4. **Substantive recommendations** - Avoid clickbait; prefer deep, thoughtful content
5. **Production-ready** - The code works; suggest improvements, not fixes

### What NOT to Do
- Don't split into multiple files (single-file simplicity is intentional)
- Don't add TypeScript (plain JS is fine for this scale)
- Don't add complex abstractions for one-time operations
- Don't commit .env or any credentials

### Potential Future Improvements (from TODO.md)
- Refactor `buildEmailHtml()` function (extract styles, separate renderers)
- Add email preview mode (`--preview` flag)
- Implement read time estimation
- Better duplicate filtering in recommendations

---

**Last Updated**: 2026-12-02
