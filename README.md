# X 記事型広告まとめ

Collection and translation scripts call the Google Gemini and SocialData APIs. They read credentials from the environment and exit with an error if a required variable is missing.

Set the variables before running a script:

```bash
export GOOGLE_API_KEY=your_google_api_key
export SOCIALDATA_API_KEY=your_socialdata_api_key
```

`translate_fix.mjs` and `fix_translate.mjs` need `GOOGLE_API_KEY`. `collect_articles.mjs` and `collect_v2.mjs` need both.

Copy `.env.example` to `.env` if you keep the values in a local file. `.env` is gitignored. These scripts do not load `.env` themselves; export the variables in your shell, or inject them with your own tooling, before you run a script.
