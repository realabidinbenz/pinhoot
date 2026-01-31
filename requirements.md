# Pinhoot - Requirements Document

## Project Overview

**Purpose:** An AI agent system that helps find high-potential Pinterest pins to refactor and repost, based on feed analysis and account context.

**Target Users:**
- Pinterest marketers managing multiple accounts
- Non-technical VAs who need simple file outputs
- Scale: 200+ Pinterest accounts

---

## Functional Requirements

### FR-1: Account Management
- **FR-1.1:** System shall allow linking a Pinterest account via public profile URL
- **FR-1.2:** System shall auto-fetch account data (boards, pins, bio) from the profile
- **FR-1.3:** System shall extract niche/topic context from account data
- **FR-1.4:** Each account shall have isolated storage (no context mixing)
- **FR-1.5:** System shall store account history to avoid duplicate recommendations

### FR-2: Feed Input
- **FR-2.1:** System shall accept feed data via browser extension export (JSON/CSV)
- **FR-2.2:** Browser extension shall capture: pin URL, title, description, image, engagement stats
- **FR-2.3:** Extension shall support one-click export to backend

### FR-3: Pin Discovery
- **FR-3.1:** System shall search Pinterest for pins matching account context
- **FR-3.2:** System shall evaluate pins on:
  - Engagement metrics (repins, saves, comments)
  - Keyword/topic relevance to account
  - Recency/trending signals
- **FR-3.3:** System shall return 100-150 recommended pins per account per week
- **FR-3.4:** System shall exclude previously recommended pins

### FR-4: Output Generation
- **FR-4.1:** System shall generate CSV/Excel files per account
- **FR-4.2:** Output shall include: pin_url, title, description, image_url, engagement_score, match_reason
- **FR-4.3:** Files shall be organized: `outputs/{account_id}/week_{date}.csv`

### FR-5: Batch Processing
- **FR-5.1:** System shall support processing all accounts in a single command
- **FR-5.2:** System shall process accounts in parallel (10 concurrent)
- **FR-5.3:** System shall notify on batch completion

---

## Non-Functional Requirements

### NFR-1: Performance
- System shall process one account in under 5 minutes
- System shall handle 200+ accounts without degradation

### NFR-2: Scalability
- Architecture shall support horizontal scaling
- Storage shall scale linearly with accounts

### NFR-3: Cost
- Pay-as-you-go model (user provides API keys)
- Target: ~$0.50/account/month at scale

### NFR-4: Reliability
- Pinterest scraping via established service (Apify)
- Fallback scraping option (Playwright)
- Caching to reduce API dependency

### NFR-5: Usability
- Non-technical VAs can access outputs via file download
- No command-line required for VAs
- Clear folder structure and file naming

---

## Technical Requirements

### TR-1: Stack
- Backend: Node.js + Express + TypeScript
- Database: SQLite (file-based)
- Job Queue: BullMQ + Redis
- AI: Claude API
- Scraping: Apify MCP (primary), Playwright MCP (fallback)

### TR-2: MCP Integration
| MCP | Purpose |
|-----|---------|
| Apify MCP | Pinterest search, profile scraping |
| Filesystem MCP | Per-account context storage |
| Playwright MCP | Backup browser automation |

### TR-3: Hosting
- VPS (DigitalOcean or similar)
- $20-40/month compute

### TR-4: APIs Required
- Apify API token (user-provided)
- Anthropic/Claude API key (user-provided)

---

## User Workflow

```
1. Admin links Pinterest profile URL
   -> System fetches and stores account context

2. User browses Pinterest feed with extension installed
   -> Extension captures visible pins

3. User clicks "Export" in extension
   -> Feed data sent to backend

4. User triggers "Generate Pins" for account
   -> System searches, scores, and selects pins
   -> CSV generated

5. VA downloads CSV from outputs folder
   -> VA refactors and reposts pins
```

---

## Constraints

| Constraint | Details |
|------------|---------|
| Pinterest Access | Public profiles only, no login required |
| Data Freshness | Pins cached for 24 hours |
| Rate Limits | Respect Pinterest's scraping limits via Apify |
| Budget | User pays their own API usage |

---

## Success Criteria

1. Successfully link a Pinterest account and extract context
2. Generate 100+ relevant pin recommendations per account
3. VAs can download and understand output files
4. Process 200 accounts within 2 hours
5. No context mixing between accounts

---

## Architecture

### System Components

```
+------------------+     +-------------------+     +------------------+
|  Account Setup   |---->|  Account Store    |---->|  Per-Account     |
|  (Profile URL)   |     |  (JSON per acct)  |     |  Context/Memory  |
+------------------+     +-------------------+     +------------------+
                                                           |
+------------------+     +-------------------+              v
|  Feed Upload     |---->|  Feed Analyzer    |---->+------------------+
|  (JSON/CSV)      |     |  (Claude AI)      |     |  Pin Searcher    |
+------------------+     +-------------------+     |  (Apify MCP)     |
                                                   +------------------+
                                                           |
                                                           v
                                                   +------------------+
                                                   |  Pin Scorer      |
                                                   |  (Claude AI)     |
                                                   +------------------+
                                                           |
                                                           v
                                                   +------------------+
                                                   |  CSV Generator   |
                                                   |  (Per Account)   |
                                                   +------------------+
```

### Data Flow

1. **Account Onboarding**
   - Input: Pinterest profile URL (e.g., `pinterest.com/username`)
   - Apify scrapes profile: boards, recent pins, bio, follower count
   - System extracts: niche keywords, aesthetic patterns, topic clusters
   - Stored in `/accounts/{account_id}/context.json`

2. **Feed Analysis**
   - Input: JSON/CSV from browser extension (pins you saw in feed)
   - Claude analyzes: what Pinterest is showing you, trending topics
   - Extracts: keywords, visual themes, engagement patterns

3. **Pin Discovery**
   - Apify searches Pinterest for related pins based on:
     - Keywords from account context
     - Topics from feed analysis
     - Trending signals
   - Returns raw candidate pins (500-1000 per search)

4. **Pin Scoring & Selection**
   - Claude scores each pin on:
     - Engagement metrics (repins, saves, comments)
     - Keyword/topic match to account
     - Recency/trending signals
     - Visual fit (based on account aesthetic)
   - Top 100-150 pins selected per account

5. **Output Generation**
   - CSV file per account: `outputs/{account_id}/week_{date}.csv`
   - Columns: pin_url, title, description, image_url, engagement_score, match_reason
   - VAs download and execute

---

## Directory Structure

```
pinhoot/
├── accounts/
│   ├── {account_id}/
│   │   ├── context.json      # Account profile, boards, niche
│   │   ├── history.json      # Past outputs (avoid duplicates)
│   │   └── settings.json     # Account-specific config
├── feeds/
│   ├── {account_id}/
│   │   └── feed_{date}.json  # Uploaded feed data
├── outputs/
│   ├── {account_id}/
│   │   └── week_{date}.csv   # VA-ready output files
├── cache/
│   └── pins/                 # Cached pin data (reduce API calls)
└── config/
    └── global.json           # API keys, defaults
```

---

## Tech Stack

| Layer | Technology | Reason |
|-------|------------|--------|
| Backend | Node.js + Express | Best MCP ecosystem support |
| Database | SQLite (file-based) | Simple, no server needed, easy backup |
| Job Queue | BullMQ + Redis | Handle 200 accounts concurrently |
| AI | Claude API | Pin analysis, scoring, context understanding |
| Scraping | Apify (primary) | Reliable, maintained, pay-per-use |
| Scraping | Playwright MCP (fallback) | Free backup option |
| Output | ExcelJS | Generate xlsx files for VAs |
| Hosting | VPS (e.g., DigitalOcean) | $20-40/month for compute |

---

## API Endpoints

### 1. Add New Account
```
POST /accounts
Body: { pinterest_url: "https://pinterest.com/username" }

-> Scrape profile via Apify
-> Extract boards, pins, bio
-> Generate niche keywords via Claude
-> Store in /accounts/{id}/context.json
-> Return account_id
```

### 2. Generate Weekly Pins
```
POST /accounts/{id}/generate
Body: { feed_file: "feed_2025-02-01.json" } (optional)

-> Load account context
-> Process feed file (if provided)
-> Search Pinterest via Apify (keywords + trends)
-> Score 500+ pins via Claude
-> Select top 100-150
-> Generate CSV
-> Return download link
```

### 3. Batch Process All Accounts
```
POST /batch/generate

-> Queue all accounts
-> Process in parallel (10 at a time)
-> Generate all CSVs
-> Notify when complete
```

---

## Cost Model (Pay-as-you-go)

User provides their own API keys. Costs scale with usage:

| Service | Pricing | Your Keys |
|---------|---------|-----------|
| Apify | ~$0.25 per 1K pins | User's Apify token |
| Claude API | ~$0.003 per 1K tokens | User's Anthropic key |
| VPS | $6-40/month (optional) | Self-hosted option |
| Redis | Free (local) or $15 (managed) | Local by default |

**Example at 200 accounts:**
- 200 accounts x 500 pins scraped = 100K pins/month = ~$25 Apify
- Analysis: ~$50-100 Claude API
- **Total: ~$75-125/month** (plus optional VPS)

---

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| Pinterest blocks scraping | High | Use Apify's proxy rotation, rate limiting |
| API costs spike | Medium | Cache aggressively, batch similar accounts |
| Context mixing between accounts | High | Strict file isolation, no shared state |
| VA confusion with files | Medium | Clear naming, readme per folder |
| Stale pin recommendations | Medium | Track history, exclude already-used pins |

---

## Implementation Phases

### Phase 1: Core Infrastructure (MVP)
- [ ] Project setup (Node.js, Express, SQLite)
- [ ] Account storage system (JSON per account)
- [ ] Apify MCP integration
- [ ] Basic Pinterest profile scraping
- [ ] CLI for testing

### Phase 2: Browser Extension
- [ ] Chrome extension for feed capture
- [ ] Captures pin URL, title, description, image, stats
- [ ] Export to JSON/CSV
- [ ] One-click upload to backend

### Phase 3: AI Analysis
- [ ] Claude API integration
- [ ] Feed analysis pipeline
- [ ] Pin scoring system
- [ ] Context extraction from profiles

### Phase 4: Pin Discovery
- [ ] Pinterest search via Apify
- [ ] Candidate pin collection
- [ ] Deduplication (vs history)
- [ ] CSV output generation

### Phase 5: Scale & Automation
- [ ] Job queue (BullMQ)
- [ ] Batch processing
- [ ] Caching layer
- [ ] Rate limiting

### Phase 6: VA Interface
- [ ] Simple web UI for file access
- [ ] Account status dashboard
- [ ] Download center

---

## Files to Create

### Backend
| File | Purpose |
|------|---------|
| `src/index.ts` | Entry point, Express server |
| `src/services/apify.ts` | Apify MCP integration |
| `src/services/claude.ts` | Claude API for analysis |
| `src/services/accounts.ts` | Account CRUD operations |
| `src/services/pins.ts` | Pin search and scoring |
| `src/services/output.ts` | CSV/Excel generation |
| `src/jobs/generate.ts` | Background job for pin generation |
| `src/routes/accounts.ts` | API routes for accounts |
| `src/routes/generate.ts` | API routes for generation |
| `package.json` | Dependencies |
| `tsconfig.json` | TypeScript config |

### Browser Extension
| File | Purpose |
|------|---------|
| `extension/manifest.json` | Chrome extension manifest |
| `extension/content.js` | Pinterest page scraper |
| `extension/popup.html` | Extension popup UI |
| `extension/popup.js` | Popup logic |
| `extension/background.js` | Service worker |
| `extension/styles.css` | Popup styling |

### Configuration
| File | Purpose |
|------|---------|
| `.env.example` | Template for API keys |
| `config/default.json` | Default settings |
