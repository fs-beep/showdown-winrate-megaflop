# Showdown Winrate Checker — Latest (Next.js + Tailwind)

- Player name + date inputs (date-only).
- Presets (Today, Last 7/30, This/Prev month, All time).
- Minimum start date **2025-07-25** enforced client & server.
- Hidden batching: **batch size = 1**, **delay = 400ms**.
- Serverless API (pages/api/eth.ts) resolves dates to blocks and fetches logs in 100k ranges.

## Dev
```bash
npm i
npm run dev
# http://localhost:3000
```

## Deploy (Vercel)
Push the folder to GitHub, import in Vercel. Node pinned via `"engines": { "node": "20.x" }`.
Optional env:
- `RPC_URL = https://carrot.megaeth.com/rpc`
- `CONTRACT_ADDRESS = 0xae2afe4d192127e6617cfa638a94384b53facec1`
