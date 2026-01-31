# Pinhoot - Implementation Plan

## Phase Overview

| Phase | Name | Description | Test Criteria |
|-------|------|-------------|---------------|
| 1 | Project Setup | Initialize project, dependencies, structure | Project runs, tests pass |
| 2 | Account Storage | CRUD for Pinterest accounts | Can create/read/update/delete accounts |
| 3 | Pinterest Scraping | Fetch profile data via Apify | Can scrape a real Pinterest profile |
| 4 | Context Extraction | AI extracts niche/keywords from profile | Returns meaningful keywords |
| 5 | Pin Search | Search Pinterest for related pins | Returns 500+ candidate pins |
| 6 | Pin Scoring | AI scores and ranks pins | Returns ranked list with scores |
| 7 | Output Generation | Generate CSV/Excel files | Valid CSV with all columns |
| 8 | Browser Extension | Chrome extension for feed capture | Can export pins from Pinterest |
| 9 | Batch Processing | Process multiple accounts | Can run 10 accounts in parallel |
| 10 | VA Interface | Simple web UI for downloads | VAs can browse and download files |

---

## Phase 1: Project Setup

**Goal:** Initialize Node.js project with TypeScript, Express, and basic structure.

### Tasks
- [ ] 1.1 Initialize npm project with TypeScript
- [ ] 1.2 Install core dependencies (Express, dotenv, etc.)
- [ ] 1.3 Create directory structure
- [ ] 1.4 Setup ESLint and Prettier
- [ ] 1.5 Create basic Express server
- [ ] 1.6 Add health check endpoint
- [ ] 1.7 Setup environment variables

### Files to Create
```
pinhoot/
├── src/
│   └── index.ts
├── package.json
├── tsconfig.json
├── .env.example
├── .gitignore
└── README.md
```

### Dependencies
```json
{
  "dependencies": {
    "express": "^4.18.2",
    "dotenv": "^16.3.1",
    "cors": "^2.8.5"
  },
  "devDependencies": {
    "typescript": "^5.3.3",
    "@types/node": "^20.10.0",
    "@types/express": "^4.17.21",
    "ts-node-dev": "^2.0.0"
  }
}
```

### Test Criteria
```bash
# Start server
npm run dev

# Test health endpoint
curl http://localhost:3000/health
# Expected: { "status": "ok" }
```

### Definition of Done
- [x] Server starts without errors
- [x] Health endpoint returns 200
- [x] TypeScript compiles without errors
- [x] Environment variables load correctly

---

## Phase 2: Account Storage

**Goal:** Implement account CRUD with JSON file storage.

### Tasks
- [ ] 2.1 Create Account interface/types
- [ ] 2.2 Implement AccountService (create, read, update, delete, list)
- [ ] 2.3 Create accounts directory structure
- [ ] 2.4 Add account API routes
- [ ] 2.5 Add input validation
- [ ] 2.6 Write unit tests

### Files to Create
```
src/
├── types/
│   └── account.ts
├── services/
│   └── accounts.ts
├── routes/
│   └── accounts.ts
└── data/
    └── accounts/
        └── .gitkeep
```

### API Endpoints
```
POST   /api/accounts              - Create account
GET    /api/accounts              - List all accounts
GET    /api/accounts/:id          - Get single account
PUT    /api/accounts/:id          - Update account
DELETE /api/accounts/:id          - Delete account
```

### Test Criteria
```bash
# Create account
curl -X POST http://localhost:3000/api/accounts \
  -H "Content-Type: application/json" \
  -d '{"pinterest_url": "https://pinterest.com/testuser"}'
# Expected: { "id": "abc123", "pinterest_url": "...", "status": "pending" }

# List accounts
curl http://localhost:3000/api/accounts
# Expected: [{ "id": "abc123", ... }]

# Get single account
curl http://localhost:3000/api/accounts/abc123
# Expected: { "id": "abc123", ... }

# Delete account
curl -X DELETE http://localhost:3000/api/accounts/abc123
# Expected: { "deleted": true }
```

### Definition of Done
- [ ] Can create account with Pinterest URL
- [ ] Can list all accounts
- [ ] Can get single account by ID
- [ ] Can update account
- [ ] Can delete account
- [ ] Data persists in JSON files
- [ ] Proper error handling for invalid inputs

---

## Phase 3: Pinterest Scraping

**Goal:** Integrate Apify to scrape Pinterest profile data.

### Tasks
- [ ] 3.1 Setup Apify client
- [ ] 3.2 Create PinterestService
- [ ] 3.3 Implement profile scraping (boards, pins, bio)
- [ ] 3.4 Store scraped data in account context
- [ ] 3.5 Add scrape endpoint
- [ ] 3.6 Handle rate limits and errors

### Files to Create
```
src/
├── services/
│   └── pinterest.ts
├── types/
│   └── pinterest.ts
└── config/
    └── apify.ts
```

### Environment Variables
```
APIFY_API_TOKEN=your_token_here
```

### API Endpoints
```
POST /api/accounts/:id/scrape    - Trigger profile scrape
GET  /api/accounts/:id/context   - Get scraped context
```

### Test Criteria
```bash
# Trigger scrape for account
curl -X POST http://localhost:3000/api/accounts/abc123/scrape
# Expected: { "status": "scraping", "job_id": "..." }

# Check context after scrape completes
curl http://localhost:3000/api/accounts/abc123/context
# Expected: {
#   "boards": [...],
#   "pins": [...],
#   "bio": "...",
#   "followers": 1234
# }
```

### Definition of Done
- [ ] Apify client connects successfully
- [ ] Can scrape a real Pinterest profile
- [ ] Extracts boards, pins, bio, follower count
- [ ] Data saved to account context.json
- [ ] Handles API errors gracefully
- [ ] Rate limiting respected

---

## Phase 4: Context Extraction

**Goal:** Use Claude to extract niche keywords and topics from profile data.

### Tasks
- [ ] 4.1 Setup Claude/Anthropic client
- [ ] 4.2 Create ClaudeService
- [ ] 4.3 Design extraction prompt
- [ ] 4.4 Implement context analysis
- [ ] 4.5 Store extracted keywords in account
- [ ] 4.6 Add analyze endpoint

### Files to Create
```
src/
├── services/
│   └── claude.ts
├── prompts/
│   └── extract-context.ts
└── types/
    └── context.ts
```

### Environment Variables
```
ANTHROPIC_API_KEY=your_key_here
```

### API Endpoints
```
POST /api/accounts/:id/analyze   - Run AI analysis on context
```

### Test Criteria
```bash
# Trigger analysis
curl -X POST http://localhost:3000/api/accounts/abc123/analyze
# Expected: {
#   "niche": "home decor",
#   "keywords": ["minimalist", "scandinavian", "interior design"],
#   "topics": ["living room", "bedroom", "DIY"],
#   "aesthetic": "clean, neutral colors, natural materials"
# }
```

### Definition of Done
- [ ] Claude API connects successfully
- [ ] Extracts meaningful niche description
- [ ] Generates 10-20 relevant keywords
- [ ] Identifies 5-10 topic clusters
- [ ] Describes visual aesthetic
- [ ] Results saved to account context

---

## Phase 5: Pin Search

**Goal:** Search Pinterest for pins matching account context.

### Tasks
- [ ] 5.1 Implement Pinterest search via Apify
- [ ] 5.2 Build search queries from keywords
- [ ] 5.3 Collect candidate pins (500-1000)
- [ ] 5.4 Deduplicate results
- [ ] 5.5 Filter out previously used pins
- [ ] 5.6 Store candidates temporarily

### Files to Create
```
src/
├── services/
│   └── pins.ts
├── types/
│   └── pin.ts
└── data/
    └── cache/
        └── .gitkeep
```

### API Endpoints
```
POST /api/accounts/:id/search    - Search for pins
GET  /api/accounts/:id/candidates - Get candidate pins
```

### Test Criteria
```bash
# Trigger pin search
curl -X POST http://localhost:3000/api/accounts/abc123/search
# Expected: { "status": "searching", "keywords": ["minimalist", ...] }

# Get candidates after search
curl http://localhost:3000/api/accounts/abc123/candidates
# Expected: {
#   "count": 547,
#   "pins": [
#     { "url": "...", "title": "...", "saves": 1234, ... },
#     ...
#   ]
# }
```

### Definition of Done
- [ ] Searches Pinterest with multiple keywords
- [ ] Returns 500+ candidate pins
- [ ] Each pin has: url, title, description, image, engagement stats
- [ ] Duplicates removed
- [ ] Previously recommended pins excluded
- [ ] Results cached for 24 hours

---

## Phase 6: Pin Scoring

**Goal:** Use Claude to score and rank pins based on account context.

### Tasks
- [ ] 6.1 Design scoring prompt
- [ ] 6.2 Implement batch scoring (handle 500+ pins efficiently)
- [ ] 6.3 Score on: engagement, relevance, recency, aesthetic fit
- [ ] 6.4 Rank pins by composite score
- [ ] 6.5 Select top 100-150 pins
- [ ] 6.6 Generate match reasons

### Files to Create
```
src/
├── services/
│   └── scoring.ts
└── prompts/
    └── score-pins.ts
```

### API Endpoints
```
POST /api/accounts/:id/score     - Score candidate pins
GET  /api/accounts/:id/ranked    - Get ranked pins
```

### Test Criteria
```bash
# Trigger scoring
curl -X POST http://localhost:3000/api/accounts/abc123/score
# Expected: { "status": "scoring", "candidates": 547 }

# Get ranked results
curl http://localhost:3000/api/accounts/abc123/ranked
# Expected: {
#   "count": 120,
#   "pins": [
#     {
#       "url": "...",
#       "score": 0.92,
#       "engagement_score": 0.95,
#       "relevance_score": 0.88,
#       "match_reason": "High saves, matches 'minimalist decor' keyword"
#     },
#     ...
#   ]
# }
```

### Definition of Done
- [ ] All candidates scored
- [ ] Scores range 0-1 with clear meaning
- [ ] Top 100-150 pins selected
- [ ] Each pin has human-readable match reason
- [ ] Scoring completes in < 2 minutes
- [ ] Efficient API token usage

---

## Phase 7: Output Generation

**Goal:** Generate VA-ready CSV/Excel files.

### Tasks
- [ ] 7.1 Install ExcelJS
- [ ] 7.2 Create OutputService
- [ ] 7.3 Generate CSV with all required columns
- [ ] 7.4 Generate Excel with formatting
- [ ] 7.5 Save to account output folder
- [ ] 7.6 Add download endpoint

### Files to Create
```
src/
├── services/
│   └── output.ts
└── data/
    └── outputs/
        └── {account_id}/
            └── .gitkeep
```

### Output Columns
```
pin_url | title | description | image_url | saves | comments | score | match_reason | scraped_at
```

### API Endpoints
```
POST /api/accounts/:id/generate  - Generate output file
GET  /api/accounts/:id/outputs   - List output files
GET  /api/accounts/:id/outputs/:filename - Download file
```

### Test Criteria
```bash
# Generate output
curl -X POST http://localhost:3000/api/accounts/abc123/generate
# Expected: { "file": "week_2025-02-01.csv", "pins": 120 }

# List outputs
curl http://localhost:3000/api/accounts/abc123/outputs
# Expected: ["week_2025-02-01.csv", "week_2025-01-25.csv"]

# Download file
curl http://localhost:3000/api/accounts/abc123/outputs/week_2025-02-01.csv -o output.csv
# Expected: Valid CSV file downloads
```

### Definition of Done
- [ ] CSV generates with correct columns
- [ ] Excel generates with formatting
- [ ] Files saved to correct folder
- [ ] Can list and download files
- [ ] File includes generation timestamp
- [ ] Handles special characters in titles

---

## Phase 8: Browser Extension

**Goal:** Chrome extension to capture pins from Pinterest feed.

### Tasks
- [ ] 8.1 Create extension manifest (v3)
- [ ] 8.2 Build content script for Pinterest
- [ ] 8.3 Extract pin data from DOM
- [ ] 8.4 Create popup UI
- [ ] 8.5 Export to JSON/CSV
- [ ] 8.6 One-click upload to backend

### Files to Create
```
extension/
├── manifest.json
├── content.js
├── background.js
├── popup.html
├── popup.js
└── styles.css
```

### Extension Features
- Detect Pinterest feed page
- Extract visible pins (url, title, image, stats)
- Show capture count in popup
- Export as JSON or CSV
- Upload directly to Pinhoot backend

### Test Criteria
```
1. Load extension in Chrome (developer mode)
2. Navigate to pinterest.com/feed
3. Click extension icon
4. Click "Capture Pins" button
5. Verify pin count shows (e.g., "Captured 47 pins")
6. Click "Export JSON"
7. Verify valid JSON file downloads
8. Click "Upload to Pinhoot"
9. Verify pins appear in backend
```

### Definition of Done
- [ ] Extension loads without errors
- [ ] Captures pins from Pinterest feed
- [ ] Extracts: url, title, description, image, saves
- [ ] Export to JSON works
- [ ] Export to CSV works
- [ ] Upload to backend works
- [ ] Handles infinite scroll (captures as user scrolls)

---

## Phase 9: Batch Processing

**Goal:** Process multiple accounts efficiently with job queue.

### Tasks
- [ ] 9.1 Install BullMQ and Redis
- [ ] 9.2 Create job queue
- [ ] 9.3 Implement batch generate endpoint
- [ ] 9.4 Process accounts in parallel (10 concurrent)
- [ ] 9.5 Track job progress
- [ ] 9.6 Send completion notification

### Files to Create
```
src/
├── jobs/
│   ├── queue.ts
│   └── generate.ts
├── workers/
│   └── generate.worker.ts
└── routes/
    └── batch.ts
```

### Environment Variables
```
REDIS_URL=redis://localhost:6379
```

### API Endpoints
```
POST /api/batch/generate         - Start batch job
GET  /api/batch/:job_id/status   - Check job status
GET  /api/batch/:job_id/results  - Get job results
```

### Test Criteria
```bash
# Start batch job
curl -X POST http://localhost:3000/api/batch/generate \
  -H "Content-Type: application/json" \
  -d '{"account_ids": ["acc1", "acc2", "acc3"]}'
# Expected: { "job_id": "batch_123", "accounts": 3, "status": "queued" }

# Check status
curl http://localhost:3000/api/batch/batch_123/status
# Expected: { "status": "processing", "completed": 1, "total": 3 }

# Get results when done
curl http://localhost:3000/api/batch/batch_123/results
# Expected: {
#   "status": "completed",
#   "results": [
#     { "account_id": "acc1", "file": "week_2025-02-01.csv", "pins": 120 },
#     ...
#   ]
# }
```

### Definition of Done
- [ ] Redis connection works
- [ ] Jobs queue successfully
- [ ] 10 accounts process in parallel
- [ ] Progress tracking works
- [ ] Failed jobs retry automatically
- [ ] Can process 50 accounts in < 30 minutes

---

## Phase 10: VA Interface

**Goal:** Simple web UI for VAs to access output files.

### Tasks
- [ ] 10.1 Create static HTML dashboard
- [ ] 10.2 List accounts with status
- [ ] 10.3 Browse output files per account
- [ ] 10.4 Download files directly
- [ ] 10.5 Show generation history
- [ ] 10.6 Add basic authentication

### Files to Create
```
src/
├── public/
│   ├── index.html
│   ├── accounts.html
│   ├── downloads.html
│   └── css/
│       └── styles.css
└── routes/
    └── ui.ts
```

### UI Pages
```
/                    - Dashboard overview
/accounts            - List all accounts
/accounts/:id        - Account detail + outputs
/accounts/:id/download/:file - Direct download
```

### Test Criteria
```
1. Navigate to http://localhost:3000/
2. See list of accounts with status indicators
3. Click account to see output files
4. Click file to download
5. Verify file downloads correctly
```

### Definition of Done
- [ ] Dashboard shows all accounts
- [ ] Can navigate to account detail
- [ ] Can see list of output files
- [ ] Can download files with one click
- [ ] Mobile-friendly design
- [ ] Basic auth protects pages

---

## Full Workflow Test

After all phases complete, run this end-to-end test:

```bash
# 1. Create account
curl -X POST http://localhost:3000/api/accounts \
  -d '{"pinterest_url": "https://pinterest.com/realuser"}'
# Save returned account_id

# 2. Scrape profile
curl -X POST http://localhost:3000/api/accounts/{id}/scrape
# Wait for completion

# 3. Analyze context
curl -X POST http://localhost:3000/api/accounts/{id}/analyze
# Verify keywords extracted

# 4. Search pins
curl -X POST http://localhost:3000/api/accounts/{id}/search
# Verify 500+ candidates

# 5. Score pins
curl -X POST http://localhost:3000/api/accounts/{id}/score
# Verify ranked results

# 6. Generate output
curl -X POST http://localhost:3000/api/accounts/{id}/generate
# Verify CSV created

# 7. Download file
curl http://localhost:3000/api/accounts/{id}/outputs/week_2025-02-01.csv -o test.csv
# Open CSV, verify 100+ pins with valid data
```

---

## Milestone Checkpoints

| Milestone | Phases | Deliverable |
|-----------|--------|-------------|
| M1: Foundation | 1-2 | Working API with account storage |
| M2: Data Pipeline | 3-4 | Can scrape and analyze Pinterest profiles |
| M3: Pin Discovery | 5-6 | Can find and rank pins |
| M4: MVP Complete | 7 | Full single-account workflow works |
| M5: Extension | 8 | Browser extension captures feed |
| M6: Scale | 9-10 | Batch processing + VA interface |

---

## Risk Checkpoints

After each phase, verify:

1. **Phase 3:** Apify doesn't get rate limited
2. **Phase 4:** Claude responses are consistent quality
3. **Phase 5:** Pinterest search returns enough results
4. **Phase 6:** Scoring is fast enough (< 2 min for 500 pins)
5. **Phase 8:** Extension works with Pinterest's DOM structure
6. **Phase 9:** Redis handles job queue reliably
