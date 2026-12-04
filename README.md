# SignalDesk

iPhone-first intelligence aggregator and full-text in-app reader for finance, macro markets, equity valuation, data science, analytics, and AI/ML.

## Stack

- Next.js App Router + TypeScript + Tailwind CSS
- `@mozilla/readability`, `jsdom`, `isomorphic-dompurify`, `rss-parser`, `lucide-react`, `recharts`, `idb`
- PWA manifest + Apple web-app meta + safe-area padding

## Run

From this repository:

```bash
npm install
npm run dev
```

Open [http://127.0.0.1:3000](http://127.0.0.1:3000).

```bash
npm run build && npm start
```

## APIs

| Route | Purpose |
| --- | --- |
| `GET /api/feeds` | Aggregate curated RSS/Atom feeds, score, tag, takeaways, SWR cache |
| `GET/POST /api/extract?url=` | Readability extraction + DOMPurify; RSS fallback |
| `POST /api/feeds/custom` | Validate + auto-discover `/feed` or `/rss` |

## Notes

- Zero mock articles. The curated library uses real public feed URLs.
- Custom feeds persist in IndexedDB. Saved articles store full extracted HTML offline.
- Lyn Alden may return HTTP 202 intermittently. IMF and Mode public RSS were unavailable at build time and were replaced with Bloomberg Markets, Databricks, and Analytics Vidhya.
