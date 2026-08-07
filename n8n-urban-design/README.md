# Urban Design Automated Content Generator 🏗️🤖

This project provides an automated, production-ready n8n workflow system that discovers new Urban Design, Architecture, and Smart City projects from trusted international sources, generates high-quality SEO-optimized articles using Google's Gemini API, and automatically publishes them as drafts to WordPress.

## Architecture & Tech Stack
- **Workflow Engine**: n8n (latest)
- **Deployment**: Docker & Docker Compose
- **AI Generation**: Google Gemini API (gemini-1.5-pro)
- **CMS**: WordPress REST API
- **Data Formats**: JSON
- **Scripting**: JavaScript (Node.js) within n8n nodes

## Workflow Steps
1. **Daily Cron Trigger**: Executes the workflow every day automatically.
2. **Fetch Latest Articles**: Pulls RSS feeds from trusted sources (ArchDaily, Dezeen, Designboom, Smart Cities Dive, UN Habitat, etc.).
3. **Filter Sources**: Rejects duplicate URLs and verifies domains against an allowed whitelist.
4. **Data Cleaning**: Extracts essential details like title, URL, publication date, author, and article body.
5. **Gemini API AI Generation**: Prompts Gemini 1.5 Pro to generate a comprehensive 1200-1800 word SEO-optimized article. Enforces a strict JSON response containing headings, summary, design analysis, and metadata.
6. **WordPress Publishing**: Posts the resulting JSON output to WordPress as a Draft, along with relevant metadata.
7. **Logging & Error Handling**: Custom error tracking, duplicate detection, and execution logging mechanisms.

## Configuration
All sensitive secrets (API Keys, Passwords) are stored securely in `.env`.

See `INSTALL.md` for deployment instructions and `API_DOCS.md` for integration details.
