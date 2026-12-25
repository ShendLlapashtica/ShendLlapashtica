<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg">
  <img src="./assets/hero-dark.svg" width="100%" alt="Shend Llapashtica, backend, data and OSINT engineer. Korea's largest car market has no API. I built one. Dealers across Europe pay for it. 5M+ vehicles searchable, 27 marketplaces read, 22 countries, 3 products in production.">
</picture>

I take markets that publish no API and turn them into data products: the
OSINT and reverse engineering that finds the data, the ingestion, the
normalisation, the API, the keys and billing, and infrastructure that costs
close to nothing per request. Three are in production, reading 27 marketplaces
in 22 countries: more than five million vehicles behind one row shape. I built
and run all of them.

**[info@shend.dev](mailto:info@shend.dev)** &nbsp;·&nbsp; [shend.dev](https://shend.dev) &nbsp;·&nbsp; [encar-api.com](https://encar-api.com) &nbsp;·&nbsp; [auto-vg.com](https://auto-vg.com) &nbsp;·&nbsp; [apiforcar.com](https://www.apiforcar.com)

Available for backend, data and platform work, full-time or contract. Websites, apps and business software for companies go through my studio, [Shega](https://shega.dev).

## In production

<table>
  <tr><td width="22%"><a href="https://encar-api.com"><b>Encar API</b></a></td><td>The Korean used-car market as a paid REST API. The source has no public API, names cars in Korean, prices them in units of 10,000 KRW and lists nearly three in ten cars twice. Dealers and importers across Europe license the clean version instead of building the pipeline. <a href="https://encar-api.com/docs">Docs</a></td></tr>
  <tr><td width="22%"><a href="https://auto-vg.com"><b>auto-vg.com</b></a></td><td>One search across 20 national used-car markets, from Canada and Switzerland to Poland, Morocco and China. Every source is verified live before it ships, and a query a market cannot answer exactly is refused rather than answered wrong.</td></tr>
  <tr><td width="22%"><a href="https://www.apiforcar.com"><b>apiforcar.com</b></a></td><td>Live listings from 21 countries as one JSON API, documented in 12 languages, with <a href="https://github.com/ShendLlapashtica/apiforcar-client">TypeScript and Python clients</a>.</td></tr>
</table>

## What I get hired for

**A market with no API.** Ingestion, normalisation, de-duplication, keys, plans, billing and docs, delivered running. [encar-api.com](https://encar-api.com) is the reference.

**A bill that grows with every request.** Edge caches with honest keys, egress moved off your servers, round trips deleted, and proof it holds under real traffic. [The write-up, with numbers.](https://github.com/ShendLlapashtica/zero-cost-browser-side-api)

**An integration that dies when the upstream changes its mind.** Pacing, circuit breaking and block detection for services that never announce a block with a status code. [polite-fetch](https://github.com/ShendLlapashtica/polite-fetch) came out of that.

**Data nobody can query.** Names in three languages, typos in the index itself, units that differ by a factor of ten thousand. [Twenty countries, one row shape.](https://auto-vg.com)

**Coding agents that leak keys.** Guardrails for commits, bundles and agent output: [leak-guard](https://github.com/ShendLlapashtica/leak-guard) and [bundle-leak-check](https://github.com/ShendLlapashtica/bundle-leak-check).

## How I get the data

OSINT and API reverse engineering, done without burdening the source, with answers that are provably right.

<table>
  <tr><td width="22%"><b>Find it</b></td><td>Read the terms and robots first, and use the official API when one exists. Otherwise: the site&#39;s own JSON API found in its network traffic, CSP <code>connect-src</code> recon, embedded page state, validation errors that reveal the schema, vocabulary and facet endpoints, per-id lookups instead of page scraping, probing the page-size cap.</td></tr>
  <tr><td><b>Stay welcome</b></td><td>One request in flight per source, rest and backoff after every signal, no per-listing fan-out, a soak period before a new source goes live, and no attempt to get past a CAPTCHA or JS challenge.</td></tr>
  <tr><td><b>Ask less</b></td><td>Demand-driven caching with no warming, cache windows set by how fast each field changes, negative caching, stale-but-marked fallbacks, payload trimming.</td></tr>
  <tr><td><b>Prove it</b></td><td>Every filter proven applied before a result is trusted, block probes from three vantage points, block detection on the final path (not the status code), health monitoring with a browser beacon.</td></tr>
</table>

## Stack

<table>
  <tr><td width="22%"><b>Languages</b></td><td>TypeScript, JavaScript, Python, SQL</td></tr>
  <tr><td><b>Backend and APIs</b></td><td>Node.js, Express, Hono, REST, OpenAPI 3.1, Zod, API keys, plans and rate limiting, MCP servers</td></tr>
  <tr><td><b>Data acquisition</b></td><td>OSINT, API reverse engineering, web data extraction, block and rate-limit analysis, de-duplication</td></tr>
  <tr><td><b>Data</b></td><td>PostgreSQL, Supabase, Row Level Security, SQL migrations, Redis, Cloudflare D1 (SQLite), ETL and normalisation</td></tr>
  <tr><td><b>Cloud and edge</b></td><td>AWS, Cloudflare Workers, R2, CDN and edge caching, Vercel, Docker, Kubernetes, GitHub Actions</td></tr>
  <tr><td><b>Frontend and mobile</b></td><td>React, Next.js, TanStack Start, Router and Query, Vite, Tailwind CSS, Capacitor (Android), Chrome extensions</td></tr>
  <tr><td><b>Testing and AI</b></td><td>Vitest, Playwright, Testing Library, Claude API, Claude Code plugins</td></tr>
</table>

## Open source

Each of these exists because something broke in production first.

<table>
  <tr><td width="22%"><a href="https://github.com/ShendLlapashtica/leak-guard"><b>leak-guard</b></a></td><td>Stops a coding agent writing an API key into a file git would commit. Still lets it into <code>.env</code>, where it belongs. 44 tests, zero dependencies.</td></tr>
  <tr><td width="22%"><a href="https://github.com/ShendLlapashtica/bundle-leak-check"><b>bundle-leak-check</b></a></td><td>Fails the build when your bundle ships a key, an internal hostname, or a global you believed was tree-shaken away. 17 tests, zero dependencies.</td></tr>
  <tr><td width="22%"><a href="https://github.com/ShendLlapashtica/polite-fetch"><b>polite-fetch</b></a></td><td>Stops your visitors getting IP-banned by a third-party API, including when the block arrives as a redirect instead of a 403. 12 tests, zero dependencies.</td></tr>
  <tr><td width="22%"><a href="https://github.com/ShendLlapashtica/cbs-zero-cost-inventory-widget"><b>zero-cost inventory widget</b></a></td><td>A live six-figure catalogue served with no server, no database and no per-view cost.</td></tr>
</table>

## I publish the bug, not the claim

- A per-minute rate limit that let all thirty requests leave in three milliseconds.
- A block detector that ignored `404`, so every block read as "nothing to see here".
- A cache header that said `s-maxage=NaN`, which every CDN silently ignores.
- A guard that threw on every call, failed open exactly as designed, and so allowed everything.

Each was found by a test, not by reading the code. Every README here says what broke.

---

Write to **[info@shend.dev](mailto:info@shend.dev)** with the role or what you need built.
