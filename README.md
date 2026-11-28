# SEEK Jobs Claude skill

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that searches SEEK job listings in Australia and New Zealand and returns them as JSON, with the [SEEK Jobs Scraper](https://apify.com/krammer/seek-jobs-scraper?utm_source=github&utm_medium=claude-skill) Actor on Apify.

## Install

```bash
npx skills add krammer0/claude-skill-seek-jobs
```

Or copy the skill folder by hand:

```bash
git clone https://github.com/krammer0/claude-skill-seek-jobs.git
cp -r claude-skill-seek-jobs/skills/seek-jobs ~/.claude/skills/seek-jobs
```

Then set the token where Claude Code runs: `export APIFY_TOKEN=<token from Apify Console > Settings > API & Integrations>`.

## Install as a Claude Code plugin

```text
/plugin marketplace add krammer0/claude-skill-seek-jobs
/plugin install seek-jobs@claude-skill-seek-jobs
```

## Try it

```text
Find data engineer jobs in Sydney and Melbourne posted in the last 7 days.
What remote data analyst jobs are open in New Zealand?
Compare the salary text of python developer jobs in Brisbane.
```

## MCP alternative

Instead of this skill you can give Claude the Actor as a tool over MCP:

```bash
claude mcp add --transport http seek-jobs "https://mcp.apify.com/?tools=krammer/seek-jobs-scraper"
```

## Cost

Each skill call uses your Apify quota. See the Actor page for pricing.

## License

MIT
