# agenticoslabs.dev

Source for the public homepage of **Agentic OS Labs** — an operating system for agents that can be trusted with real work.

## Live

- **Production:** <https://www.agenticoslabs.dev/>
- **Apex:** <https://agenticoslabs.dev/> — redirects to `www`
- **Organization:** <https://github.com/agentic-os-labs>

## About the page

A single-page introduction to the company and the systems it is building:

- **The gap** — why agents need bounded authority, cost control, and a durable record of their effects.
- **The model** — Task, Lease, Effect, and Continuity as the four primitives of accountable autonomy.
- **Workflows** — software delivery, desktop and web work, and running a real operation.
- **Projects** — Agentic OS, Tessera, and Workspace.

## Stack

Hand-written HTML and CSS: no framework, no JavaScript runtime, no build step, and no package dependencies. The page consists of one HTML document and one stylesheet, with an SVG favicon and Organization JSON-LD for search engines.

| File | Purpose |
| --- | --- |
| `index.html` | Page content, accessibility markup, metadata, and structured data |
| `styles.css` | Design tokens, layout, responsive rules, and visual treatment |
| `favicon.svg` | Site icon |
| `CNAME`, `.nojekyll` | Legacy GitHub Pages configuration; production is served by Vercel |

## Local preview

Serve the repository root with any static file server, then open <http://localhost:8000>:

```sh
python -m http.server 8000
```

Opening `index.html` directly via `file://` may not load the root-relative stylesheet and favicon.

## Editing and deployment

Edit `index.html` or `styles.css`, then commit and push to `main`. Vercel deploys the repository root automatically; there is no build command or output directory.

- `https://www.agenticoslabs.dev/` is the primary URL.
- `https://agenticoslabs.dev/` redirects to it.
- Keep the canonical link, `og:url`, and JSON-LD `url` pointed at `https://www.agenticoslabs.dev/`.
- DNS is managed in Cloudflare; the custom domain and redirect are configured in the Vercel project.
