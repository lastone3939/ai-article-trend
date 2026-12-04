# AI Article Trend

`index.html` loads `site_data.json` only. The Node scripts that collect and translate posts run locally and are not used by the GitHub Pages site.

## Environment variables

The scripts read API keys from the environment and exit with an error if a required variable is missing. Copy `.env.example` to `.env`, fill in the values, and load it before you run a script. Do not commit `.env`.

```bash
cp .env.example .env
set -a
source .env
set +a
```

Or export them in your shell (set each value to your own key):

```bash
export GOOGLE_API_KEY=
export SOCIALDATA_KEY=
```

| Variable | Scripts |
| --- | --- |
| `GOOGLE_API_KEY` | `translate_fix.mjs`, `fix_translate.mjs`, `collect_v2.mjs`, `collect_articles.mjs` |
| `SOCIALDATA_KEY` | `collect_v2.mjs`, `collect_articles.mjs` |
