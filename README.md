# Pour Over for Raindrop ☕

Your read later bookmarks, brewed fresh and delivered to your inbox. Clean formatting, dark and light mode support, and optional article recommendations. Works as a GitHub Action for automated delivery or run locally.

**[Project page →](https://penston.studio/pour-over/)**

## ✨ Features

- **📚 Recent Bookmarks**: Pulls up to 7 of your most recent "Read Later" saves
- **🔎 Recommendations** *(optional)*: Up to 5 articles from NewsAPI, matched to your most-used tags, one per site
- **🎨 Beautiful Emails**: Responsive email layout with native dark mode support
- **📱 Mobile Friendly**: Optimized for both macOS Mail and iOS Mail
- **🔄 Fully Automated**: Runs on a configurable schedule via GitHub Actions (or manually)
- **🛡️ Robust Error Handling**: Retry logic with exponential backoff for API calls
- **📊 Rich Metadata**: Includes favicons, cover images, excerpts, tags, and source information

## 📬 Email Preview

Emails are styled to feel like a lightweight editorial newsletter:
- Serif title typography
- Cover images and short excerpts
- Clear tags and source metadata
- Responsive design that adapts to light/dark mode
- Friendly sign-off message

## 🚀 Quick Start

### Option 1: GitHub Actions (Recommended)

1. **[Fork this repository](https://github.com/penston-studio/pour-over-for-raindrop/fork)**
2. **Add repository secrets** (Settings → Secrets and variables → Actions):
   - `RAINDROP_TOKEN` — Get from [Raindrop.io Settings](https://app.raindrop.io/settings/integrations)
   - `COLLECTION_ID` — Find in your collection URL: `https://app.raindrop.io/my/{COLLECTION_ID}`
   - `ARCHIVE_ID` — (optional) ID of an archive collection, needed for recommendations
   - `SMTP_USER` — Your email address (login for your SMTP provider)
   - `SMTP_PASS` — App-specific password (see [Email Providers](#-email-providers) below)
   - `TO_EMAIL` — Where to send the digest
   - `FROM_EMAIL` — From address (usually same as SMTP_USER)
   - `NEWSAPI_KEY` — (optional) Free key from [newsapi.org](https://newsapi.org/register), also needed for recommendations. Locally, the same value is called `NEWS_API_KEY`

   > **Note:** The default SMTP configuration uses iCloud Mail (`smtp.mail.me.com`). To use Gmail, Outlook, or another provider, also set `SMTP_HOST` and `SMTP_PORT` secrets. See [Email Providers](#-email-providers) below.

3. **Turn on Actions** — GitHub switches workflows off in new forks. Open the Actions tab, enable workflows, and make sure "Pour Over for Raindrop" is enabled
4. **Send a test**: Actions tab → "Pour Over for Raindrop" → "Run workflow". A manual run ignores the schedule and sends right away

### Option 2: Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/penston-studio/pour-over-for-raindrop.git
   cd pour-over-for-raindrop
   ```

2. **Install dependencies** *(local testing only — not needed for GitHub Actions)*
   ```bash
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp env.example .env
   # Edit .env with your actual values
   ```

4. **Run the script**
   ```bash
   npm start
   ```

See [SETUP.md](./SETUP.md) for detailed local development instructions.

## ⚙️ Configuration

### Required Environment Variables

| Variable | Description | Where to Get It |
|----------|-------------|-----------------|
| `RAINDROP_TOKEN` | Raindrop.io API token | [Raindrop.io Settings](https://app.raindrop.io/settings/integrations) |
| `COLLECTION_ID` | Your "Read Later" collection ID | URL: `https://app.raindrop.io/my/{COLLECTION_ID}` |
| `SMTP_USER` | SMTP login (your email address) | Your email provider |
| `SMTP_PASS` | SMTP app-specific password | See [Email Providers](#-email-providers) |
| `FROM_EMAIL` | From email address | Usually same as SMTP_USER |
| `TO_EMAIL` | Recipient email address | Your email address |

### Optional Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `ARCHIVE_ID` | Archive collection ID for tag-based recommendations | None |
| `NEWS_API_KEY` | NewsAPI key for recommendations (free at [newsapi.org](https://newsapi.org)). The GitHub secret is named `NEWSAPI_KEY` | None |
| `DIGEST_SCHEDULE` | When to send: `daily`, `weekly`, or day names like `mon,wed,fri` | `weekly` (Sunday) |
| `DIGEST_TIME` | Time of day: `morning`, `noon`, or `night` (see [Schedule](#-schedule)) | `morning` |
| `SMTP_HOST` | SMTP server hostname | `smtp.mail.me.com` (iCloud) |
| `SMTP_PORT` | SMTP server port | `587` |
| `SMTP_SECURE` | Use TLS (set to `true` for port 465) | `false` |

### Customization

You can modify these constants in `pour-over.js`:

- `MAX_ITEMS_TO_SHOW` (default: 7) — Number of recent items to include
- `MIN_ITEMS_THRESHOLD` (default: 5) — The digest is sent only when the collection has more items than this
- `RECOMMENDATIONS_COUNT` (default: 5) — Number of recommendations
- `TOP_TAGS_COUNT` (default: 10) — Number of top tags to use for recommendations

## 📧 Email Providers

The default configuration uses iCloud Mail, but you can use any SMTP provider. Here are setup instructions for common providers:

### iCloud (Default)

1. Go to [Apple ID Management](https://appleid.apple.com/account/manage)
2. Sign in and navigate to "App-Specific Passwords"
3. Generate a new password for "Raindrop Digest"
4. Use your `@icloud.com` email as `SMTP_USER`

No need to set `SMTP_HOST` or `SMTP_PORT` — the defaults work for iCloud.

### Gmail

1. Enable 2-Factor Authentication on your Google account
2. Go to [App Passwords](https://myaccount.google.com/apppasswords)
3. Generate an app password for "Mail"

```
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
```

### Outlook

1. Enable 2-Factor Authentication on your Microsoft account
2. Go to [Security Settings](https://account.microsoft.com/security)
3. Create an app password under "Additional security options"

```
SMTP_HOST=smtp-mail.outlook.com
SMTP_PORT=587
SMTP_USER=your_email@outlook.com
SMTP_PASS=your_app_password
```

### Other Providers

**Fastmail:** `SMTP_HOST=smtp.fastmail.com`, `SMTP_PORT=587`, with your full email as `SMTP_USER`. See `env.example` for ready-to-copy blocks.

## 🕒 Schedule

No cron editing required. Set two GitHub secrets to control when your digest arrives:

| Secret | Options | Default |
|--------|---------|---------|
| `DIGEST_SCHEDULE` | `daily`, `weekly`, `monday`, `mon,wed,fri`, `tue-thu`, `sat,sun` | `weekly` (Sunday) |
| `DIGEST_TIME` | `morning` (15:00 UTC), `noon` (19:00 UTC), `night` (03:00 UTC) | `morning` |

**Examples:**
- Every weekday morning → `DIGEST_SCHEDULE=mon,tue,wed,thu,fri` + `DIGEST_TIME=morning`
- Tuesday and Thursday at noon → `DIGEST_SCHEDULE=tue,thu` + `DIGEST_TIME=noon`
- Daily at night → `DIGEST_SCHEDULE=daily` + `DIGEST_TIME=night`
- Just Sundays in the morning (default) → no secrets needed

**Time zones:** the times are fixed in UTC. In US Pacific time, `morning`, `noon` and `night` are 8am, 12pm and 8pm in summer, and an hour earlier in winter. Days are also counted in UTC, so with `night`, pick the day *after* the Pacific evening you want (`mon` arrives Sunday evening).

**Delays:** GitHub often starts scheduled runs late, sometimes by hours. Your digest still sends, it just arrives later. If you forked before December 2026, sync your fork to get this fix.

## 🛠️ How It Works

1. **Fetches Recent Bookmarks**: Retrieves your most recent "Read Later" items from Raindrop.io
2. **Analyzes Tags**: (Optional) With `ARCHIVE_ID` and a NewsAPI key set, ranks tags from both collections, counting Read Later three times as heavily
3. **Finds Recommendations**: (Optional) Searches NewsAPI once per top tag, skipping listicles, things you've saved and repeat sites
4. **Builds Email**: Creates a beautifully formatted HTML email with all content
5. **Sends Digest**: Delivers the email via SMTP

## 🔧 Troubleshooting

### Email Not Sending

- Verify SMTP credentials in your `.env` file or GitHub secrets
- Many providers require an app-specific password rather than your regular account password
- Check that `FROM_EMAIL` and `TO_EMAIL` are set correctly
- If using a non-iCloud provider, make sure `SMTP_HOST` and `SMTP_PORT` are set correctly
- Test SMTP connection: The script will verify the connection before sending

### No Items in Digest

- The script needs at least 6 items in your Read Later collection (more than `MIN_ITEMS_THRESHOLD`)
- Check that `COLLECTION_ID` matches your actual Read Later collection
- Verify your `RAINDROP_TOKEN` is valid and has access to the collection

### Recommendations Not Working

- Set both `ARCHIVE_ID` and the NewsAPI key (`NEWSAPI_KEY` as a GitHub secret, `NEWS_API_KEY` in `.env`)
- Recommendations come from your tags, so your bookmarks need some
- Get a free NewsAPI key at [newsapi.org](https://newsapi.org/register)
- The script will gracefully skip recommendations if NewsAPI fails

### GitHub Actions Failing

- Verify all required secrets are set in repository settings
- Scheduled runs stopped? GitHub disables schedules in forks by default, and in public repositories after 60 days without activity. Re-enable the workflow in the Actions tab
- Check the Actions tab for detailed error logs
- Test locally first: `npm start` to ensure code works
- Ensure Node.js version in workflow matches your local version

## 📁 Project Structure

```
pour-over-for-raindrop/
├── .github/
│   └── workflows/
│       └── digest.yml        # GitHub Actions automation
├── CODE_OF_CONDUCT.md        # Community guidelines
├── .env                      # Your secrets (gitignored)
├── env.example               # Template for .env
├── package.json              # Dependencies and scripts
├── pour-over.js              # Main script
├── README.md                 # This file
├── SETUP.md                  # Detailed setup guide
├── CONTRIBUTING.md           # Contribution guidelines
├── SECURITY.md               # Security information
├── LICENSE                   # MIT License
└── TODO.md                   # Development roadmap
```

## 🧪 Development

See [Local Development](#option-2-local-development) above to run it on your machine.

### Testing Without Sending Email

You can modify the script to save HTML to a file instead of sending:

```javascript
// In pour-over.js, comment out:
// await sendEmail(html);

// Add instead:
import { writeFileSync } from 'fs';
writeFileSync('preview.html', html);
console.log('Preview saved to preview.html');
```

## 💙 Supporting Friedreich's Ataxia Research

Pour Over is free, and always will be. If it saves you time, consider passing it forward.

The [Friedreich's Ataxia Research Alliance (FARA)](https://www.curefa.org/) is a nonprofit funding research into a progressive neurological condition with no known cure that directly impacts my family.

**[Donate to FARA →](https://www.curefa.org/donate)**

## 📝 License

MIT License — see [LICENSE](./LICENSE) for details.

## 🙏 Acknowledgments

- [Raindrop.io](https://raindrop.io/) for the bookmarking API
- [NewsAPI](https://newsapi.org/) for article recommendations
- Built with Node.js, Axios, Nodemailer, and Day.js

---

**Made with ❤️ for better bookmark management**
