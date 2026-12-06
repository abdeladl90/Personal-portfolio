# Ahmad Nabil portfolio

Static site: `index.html` + `img/`. No build step.

Hosted on Cloudflare Workers (static assets), configured in `wrangler.jsonc`.
`.assetsignore` keeps repo files (README, config, .git) from being served.

Deploy:

```bash
npx wrangler deploy
```

Live: https://personal-portfolio.abdeladl90.workers.dev
