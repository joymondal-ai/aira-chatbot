# Aira

The chat assistant on [aixpertshub.com](https://aixpertshub.com). A single Cloudflare Worker that adds a chat button to each page and answers questions about AI Xperts Hub with Workers AI, falling back to ready-made answers when the daily free limit runs out.

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/joymondal-ai/aira-chatbot)

- Edit `FACTS` and `QUICK` in `src/index.js` when prices or services change.
- The route in `wrangler.jsonc` is for aixpertshub.com. Change it to use the Worker on another site.
- To remove Aira from the site, delete the route `aixpertshub.com/*` from the Worker.

## License

[MIT](LICENSE)
