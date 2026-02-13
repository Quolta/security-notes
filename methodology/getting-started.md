# Bug Bounty: Getting Started Methodology

## Phase 1: Reconnaissance

1. **Read the scope document.** Know what's in and out of scope before touching anything.
2. **Passive recon first:**
   - `subfinder` — enumerate subdomains
   - `waybackurls` — find historical endpoints/parameters
   - Wappalyzer — identify tech stack
   - `crt.sh` — certificate transparency logs
3. **Map the app manually.** Create a test account. Click everything. Use Burp Suite as proxy to capture all requests.
4. **Identify interesting endpoints.** Profile pages with user IDs, API endpoints with parameters, file uploads, password resets, sharing mechanisms.

## Phase 2: What to Hunt First (in order)

1. **Information Disclosure** — exposed `.git`, `.env`, backups, stack traces, verbose errors. Zero skill required.
2. **IDOR** — change numeric IDs in URLs/API params to access other users' data. Most common beginner find.
3. **Subdomain Takeover** — use `subzy`/`subjack` to check for expired third-party service pointers.
4. **XSS** — test input fields, URL params, HTTP headers for reflected XSS. Understand reflected vs stored vs DOM.
5. **Broken Access Control** — can a low-priv user hit admin endpoints? Can user A modify user B's resources?

## Phase 3: Essential Tools

**Install first:**
- Burp Suite Community Edition (proxy — non-negotiable)
- subfinder (subdomain enumeration)
- httpx (probe for live servers)
- waybackurls (historical URL discovery)
- Wappalyzer (browser extension)
- Firefox DevTools (DOM inspection)

**Install later:**
- nuclei (template scanner — recon only, don't submit raw output)
- ffuf (directory brute-forcing)
- ParamSpider (URL parameter discovery)
- nmap (port scanning when network assets in scope)

**Don't bother yet:**
- SQLMap, Metasploit, exploit frameworks — encourages spray-and-pray

## Phase 4: Mistakes to Avoid

1. Don't submit automated scanner output — it's already been found
2. Don't target-hop — commit to ONE target for 7+ days
3. Don't ignore the scope — out-of-scope testing gets you banned
4. Write good reports — steps to reproduce, screenshots, impact statement
5. Don't only chase critical bugs — medium/low bugs pay and are more common
6. Read 50+ disclosed reports on hacktivity before starting
7. Always demonstrate business impact — "stored XSS in merchant dashboard that hijacks admin sessions" not just "I found XSS"
