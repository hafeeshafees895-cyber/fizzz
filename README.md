# FIZZZZ

Personal AI assistant, dark neon cyan/red terminal UI, backed by Claude through a server-side proxy.

## Structure
```
index.html                     -> the app
netlify/functions/chat.js      -> serverless proxy, holds the API key server-side
netlify.toml                   -> Netlify config
```

## Deploy (Netlify)
1. Push this folder to a GitHub repo (or drag-and-drop the folder into Netlify's deploy UI).
2. In Netlify: Site settings -> Environment variables -> add
   `ANTHROPIC_API_KEY = sk-ant-...`
3. Deploy. Netlify auto-detects `netlify/functions` and serves `chat.js` at `/api/chat`.
4. Open the site — no key prompt, chat works immediately.

## Local testing
Requires the Netlify CLI:
```
npm install -g netlify-cli
netlify dev
```
This runs the function locally and proxies `/api/chat` correctly. Opening `index.html` directly in a browser (file://) will NOT work since there's no server to hit — you need `netlify dev` or a real deploy.

## Notes
- Model is pinned to `claude-sonnet-4-6` in `chat.js`. Change it there if needed.
- The FIZZZZ persona/system prompt lives in `index.html` as the `SYSTEM_PROMPT` constant — edit it there.
- Nothing sensitive is stored client-side anymore; the key never reaches the browser.
