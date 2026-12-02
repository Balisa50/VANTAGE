# VANTAGE

A daily technology briefing, produced automatically.

Live: [vantage-ab.vercel.app](https://vantage-ab.vercel.app)

## What it does

Hundreds of thousands of technology articles are published every day, and most
add little. VANTAGE gathers stories from six regions (Africa, Asia, Europe, the
Americas, MENA and Oceania) across six categories: startups, policy, large
technology firms, markets, infrastructure and AI. It writes a short summary of
each and scores it by significance, so the briefing can be skimmed rather than
read in full.

The pipeline runs once a day on a schedule, without manual input.

## Stack

- Next.js
- A language-model API for summaries and scoring
- Vercel for hosting and the scheduled pipeline

## Running locally

```bash
npm install
cp .env.example .env.local   # add your API key
npm run dev
```

In production the pipeline runs on a cron schedule. For local testing, call
`/api/trigger` to run it once.

Environment variable: `ANTHROPIC_API_KEY`.

## Limitations

The significance score is produced by a language model and reflects its
judgement, not a validated measure, and generated summaries can contain errors.
