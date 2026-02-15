# AI For Skill – Technical Design Document

## 1. System Architecture Overview

### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        CREATOR BROWSER CLIENT                           │
│         (Next.js 14+ | Dashboard | Kanban | Text/Full Editor)          │
└────────────────────────────┬──────────────────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │   CloudFront    │  (CDN + Static Assets)
                    │  + Lambda@Edge  │
                    └────────┬────────┘
                             │
        ┌────────────────────▼────────────────────┐
        │  Application Load Balancer (ALB)        │
        │         (Route to FastAPI)              │
        └────────────────────┬────────────────────┘
                             │
        ┌────────────────────▼────────────────────┐
        │   FastAPI Backend (ECS Fargate)         │
        │  • JWT Authentication                   │
        │  • Request Validation                   │
        │  • Agent Workflow Orchestration         │
        │  • Session Management                   │
        └────────────────────┬────────────────────┘
                             │
        ┌────────────────────▼────────────────────────────────────────┐
        │         LangGraph Multi-Agent Orchestration                 │
        │                                                              │
        │  ┌──────────────┐ ┌──────────────┐ ┌─────────────────────┐ │
        │  │  Supervisor  │ │ Onboarding   │ │  Research/Trend     │ │
        │  │   (Router)   │ │   Agent      │ │  Agent              │ │
        │  └──────────────┘ └──────────────┘ └─────────────────────┘ │
        │                                                              │
        │  ┌──────────────┐ ┌──────────────┐ ┌─────────────────────┐ │
        │  │ Refinement   │ │ Repurposing  │ │  Motivation         │ │
        │  │   Agent      │ │   Agent      │ │  Agent              │ │
        │  └──────────────┘ └──────────────┘ └─────────────────────┘ │
        └────────────────────┬────────────────────────────────────────┘
                             │
        ┌────────────────────▼────────────────────┐
        │    Persistent State & Configuration     │
        │  • PostgreSQL + pgvector (RDS)          │
        │  • Creator profiles & embeddings        │
        │  • Kanban board state                   │
        │  • LangGraph checkpoints                │
        │  • Transcripts & metadata               │
        └────────────────────┬────────────────────┘
                             │
    ┌────────────┬───────────┼────────┬──────────┐
    │            │           │        │          │
    ▼            ▼           ▼        ▼          ▼
  ┌────┐  ┌───────────┐  ┌─────┐  ┌──────┐  ┌──────┐
  │ S3 │  │   SQS     │  │Redis│  │Tavily│  │ Exa  │
  │    │  │ (Async)   │  │Cache│  │API   │  │API   │
  └────┘  └─────┬─────┘  └─────┘  └──────┘  └──────┘
               │
          ┌────▼───────────────────┐
          │  ECS Fargate Workers    │
          │  • FFmpeg Processing    │
          │  • Whisper STT          │
          │  • Embedding Generation │
          └────────────────────────┘
```

---

## 2. System Components

### 2.1 Edge and Delivery Layer

**Route53 → CloudFront → S3 + Lambda@Edge**

- **Route53**: Domain Name System management with health monitoring
- **CloudFront**: Content Delivery Network with edge caching and gzip compression
- **Lambda@Edge**: Custom request headers, geographic restrictions, and request transformation
- **S3 Origin**: Static asset storage (CSS, JavaScript, images)

**Next.js Frontend via Lambda + SST/OpenNext**:
- Server-Side Rendering (SSR) for search engine optimization
- Server Actions for form processing without client-side JavaScript
- API routes deployed as Lambda functions
- Middleware implementation for rate limiting, Cross-Origin Resource Sharing, and authentication verification

### 2.2 API Gateway and Backend Layer

**Application Load Balancer → FastAPI Application**

```
Deployment Environment: Public subnet
Container Platform: ECS Fargate
Programming Language: Python 3.11+
Web Framework: FastAPI with asynchronous support
```

**Core Responsibilities**:
1. **Authentication Management**: JWT token validation with refresh token mechanisms
2. **Request Validation**: Pydantic model-based data integrity verification
3. **Routing Logic**: REST API endpoints for frontend communication
4. **Agent Workflow Coordination**: Request reception and LangGraph workflow initiation
5. **Response Standardization**: Consistent JSON response formatting


**Auto-Scaling Configuration**:
- Target metrics: 70% CPU utilization and 80% memory utilization
- Task count range: 2-10 ECS tasks
- Health monitoring: 30-second intervals
- Deregistration delay: 30 seconds

### 2.3 Multi-Agent AI Orchestration Layer

**LangGraph State Machine Implementation**

- **Graph-based Workflow**: Node-based agent architecture with transition edges
- **State Persistence**: Checkpoint mechanisms for fault tolerance and recovery
- **Memory Management**: Persistent state storage in RDS for workflow continuity
- **Human-in-the-Loop Integration**: Creator approval gates for workflow progression
- **Tool Integration**: External API invocation through LangChain tool framework

#### 2.3.1 Supervisor/Router Agent

**Function**: Central workflow dispatcher and coordination authority

**Operational Responsibilities**:
- Request routing to specialized agents based on request classification
- Workflow state transition management
- Multi-step orchestration handling (onboarding → profile creation → content refinement)
- Fallback strategy implementation for agent failures
- Interaction logging for audit trail maintenance

**Input Parameters**: Request classification (onboarding, content_refinement, repurposing)
**Output Results**: Target agent designation and context data transfer

#### 2.3.2 Onboarding Agent

**Function**: Initial creator profile establishment and style analysis

**Operational Workflow**:
1. Instagram/YouTube handle reception
2. Public profile data collection via Apify/Playwright integration
3. Content analysis for themes, posting patterns, and engagement metrics
4. Inspiration and role model identification through follower/mention analysis
5. Style embedding generation for voice and communication pattern capture
6. Personalized welcome message creation (3-5 tailored messages)
7. Profile and embedding storage in RDS with pgvector integration

**Integrated Tools**:
- Apify: Social media data collection APIs
- Playwright: Direct webpage content extraction
- OpenAI Embeddings: Style and voice vector generation
- Tavily: Niche trend analysis for creator categorization

**Output Data**: Creator profile object for database storage

#### 2.3.3 Research/Trend Agent

**Function**: Content hook and trend identification for idea enhancement

**Operational Workflow**:
1. Creator input analysis for topic and theme extraction
2. Parallel search execution across multiple data sources:
   - Tavily Search (primary): Real-time trend analysis with social signal integration
   - Exa (semantic): Intent-based deep content exploration
   - Firecrawl: Comprehensive webpage content extraction
   - Serper/SerpAPI (fallback): Broad search engine result processing

3. Relevance-based result prioritization considering creator style alignment
4. Hook, example, and storytelling angle extraction with source attribution
5. Structured findings presentation: trending elements, counter-perspectives, narrative frameworks

**Integrated Tools**:
- **Tavily Search API**: Real-time trend monitoring with social platform signal analysis
- **Exa API**: Semantic and intent-driven search capabilities
- **Firecrawl**: Comprehensive webpage content extraction with Markdown conversion
- **Serper/SerpAPI**: Comprehensive search engine result processing
- **Browser Automation Tools** (Playwright): Public social media content access

**Output Data**: Trend analysis context object with relevance metrics

#### 2.3.4 Refinement Agent

**Role**: Enhance user's rough idea while preserving voice

**Workflow**:
1. Receive: creator's rough input + trend context + creator's style embedding
2. Retrieve creator's past content embeddings from pgvector
3. Analyze: What's the intention? How does creator usually structure?
4. Generate suggestions (not full content):
   - Hook variations (using creator's style)
   - Structure options (series? split into parts?)
   - Example timestamps (for video)
   - Tone adjustments (stay true to creator)
5. Present suggestions for creator approval
6. Store approved suggestions in RDS for Kanban

**Tools**:
- LangChain memory: Retrieve creator's past content + style
- pgvector: Similarity search for comparable past content
- Tavily: Quick relevance check on suggestions
- OpenAI: Generate variations preserving tone

**Output**: Refined idea card with multiple suggestions, ready for Kanban

#### 2.3.5 Repurposing Agent

**Role**: Long-form → short-form clip extraction & captioning

**Workflow**:
1. Receive: Media URL (YouTube, podcast, S3)
2. **Download Phase**: Fetch file via S3 presigned URL or direct download
3. **Audio Extraction**: FFmpeg extract audio stream (consistent 128 kbps mono/stereo)
4. **Transcription Phase**:
   - Run Whisper (local, containerized) on audio
   - Get transcript with word-level timestamps
5. **Clip Scoring Phase**:
   - Split transcript into 20-30s clips
   - For each clip, extract key topic(s)
   - Run Tavily/Exa search: Is this topic trending NOW?
   - Score by relevance + novelty + creator's niche alignment
6. **Captioning Phase**:
   - Generate captions with emphasis (bold key words)
   - Sync captions to video using timestamps
7. **Output Phase**:
   - Generate clip MP4 with captions via FFmpeg
   - Store in S3 with metadata (relevance score, topic tags)
   - Create Kanban cards for creator review

**Tools**:
- **FFmpeg**: Audio/video processing, splitting, captioning
- **Whisper (local)**: Speech-to-text with timestamps (deployed in ECS worker)
- **Tavily/Exa**: Trend validation for each clip topic
- **ImageMagick**: Subtitle rendering (fallback to FFmpeg)

**Output**: List of clip objects: `{ clip_video_path, captions, relevance_score, topic_tags }`

#### 2.3.6 Motivation Agent

**Role**: Positive reinforcement, burnout prevention, mental health support

**Triggers**:
- Creator logs in
- Completes idea submission
- Publishes content
- Session reaches 2+ hours
- No activity in 3 days

**Responses**:
1. **Encouragement** (on idea/refinement):
   - "This idea aligns perfectly with your style — your authenticity will shine!"
   - Extract creator's strength area from profile, reference it

2. **Progress celebration**:
   - "You've created 12 ideas this week — way to stay consistent!"
   - Track streaks, milestones, personal bests

3. **Burnout nudge**:
   - "You've been at it for 2.5 hours — time for a break? Step outside, hydrate!"
   - Suggest specific, **caring** actions

4. **Break suggestion**:
   - "Maybe take 2-3 days off from ideation? Inspiration comes from living!"

5. **Post-mortem feedback**:
   - "Your authentic energy in Reel #45 drove 2.3x avg engagement — keep being YOU!"

**Tools**:
- Session tracking: Monitor time on platform
- Analytics: Fetch posted content performance (Apify)
- Positive reinforcement templates: Context-aware messages

**Output**: Motivational message + optional action (suggest break, celebrate win)

---

## 3. Data Layer & Storage

### 3.1 PostgreSQL (Amazon RDS)

**Tier**: Private subnet, automated backups, read replicas

**Schema** (abbreviated):

```sql
-- Creators
CREATE TABLE creators (
  id UUID PRIMARY KEY,
  instagram_handle VARCHAR UNIQUE,
  youtube_channel_id VARCHAR,
  profile_summary TEXT,
  style_embedding vector(1536),     -- OpenAI embeddings
  inspiration_list JSONB,           -- Array of idol profiles
  preferences JSONB,                -- Content preferences
  onboarded_at TIMESTAMPTZ,
  last_activity_at TIMESTAMPTZ
);

-- Ideas / Kanban Cards
CREATE TABLE ideas (
  id UUID PRIMARY KEY,
  creator_id UUID REFERENCES creators(id),
  original_input TEXT,              -- Raw user input
  refined_content JSONB,            -- Suggestions from Refinement Agent
  current_status VARCHAR,           -- ideas|in_progress|ready|posted|postmortem
  trend_context JSONB,              -- Research Agent findings
  created_at TIMESTAMPTZ,
  updated_at TIMESTAMPTZ
);

-- Transcripts & Clips
CREATE TABLE clips (
  id UUID PRIMARY KEY,
  creator_id UUID REFERENCES creators(id),
  source_media_url VARCHAR,
  transcript TEXT,
  timestamps JSONB,                -- Word timings
  generated_clips JSONB,           -- Array: {clip_path, topic, score, captions}
  processing_status VARCHAR,       -- pending|processing|complete|failed
  created_at TIMESTAMPTZ
);

-- LangGraph State Checkpoints
CREATE TABLE agent_checkpoints (
  workflow_id UUID PRIMARY KEY,
  creator_id UUID REFERENCES creators(id),
  current_agent VARCHAR,
  state_data JSONB,                -- Serialized LangGraph state
  checkpoint_ts TIMESTAMPTZ,
  ttl_hours INT DEFAULT 72
);

-- Analytics / Lessons Learned
CREATE TABLE post_mortems (
  id UUID PRIMARY KEY,
  creator_id UUID REFERENCES creators(id),
  idea_id UUID REFERENCES ideas(id),
  posted_content_url VARCHAR,
  metrics JSONB,                   -- Engagement, reach, save rate
  ai_insights TEXT,                -- "Hook landed well, consider X next time"
  created_at TIMESTAMPTZ
);

-- Vector Index on embeddings for fast similarity search
CREATE INDEX idx_style_embedding ON creators USING ivfflat (style_embedding vector_cosine_ops);
```

**pgvector Extension**:
- Semantic similarity: Find creators with similar styles
- Content similarity: Retrieve past ideas similar to new one
- Embedding-based search: Fast retrieval of reference content

### 3.2 Amazon S3

**Buckets**:

1. **aiforskill-media**
   - Store uploaded long-form videos (YouTube downloads, podcasts)
   - Raw audio extracted via FFmpeg
   - Generated clips (post-processing)
   - Lifecycle: Delete clips after 30 days (unless saved)

2. **aiforskill-static**
   - CloudFront origin for frontend assets
   - Versioned builds, cache busting

3. **aiforskill-embeddings** (optional)
   - Pre-computed style embeddings for bulk creator imports
   - Backup of pgvector data

**Access**: Presigned URLs for secure, temporary access (no public uploads)

### 3.3 ElastiCache (Redis)

**Purpose**: Sessions, rate limiting, caching

```
Key patterns:
- session:{jwt_token} → creator_id, expiry
- ratelimit:{creator_id}:{endpoint} → request_count, window_start
- cache:ideas:{idea_id} → cached refinement suggestions (TTL 1 hour)
- motivation:streak:{creator_id} → daily_streak_count
```

**Eviction**: LRU when max memory reached
**Multi-AZ**: Enabled for failover
**Encryption**: At-rest + in-transit TLS

---

## 4. Async Processing Pipeline

### 4.1 Amazon SQS for Job Queuing

**Queues**:

1. **agent-workflows**: High-priority agent orchestration jobs
   - Routing, onboarding, refinement tasks
   - Visibility timeout: 5 minutes
   - Dead-letter queue after 3 failures

2. **media-processing**: Long-running media jobs
   - Repurposing (FFmpeg + Whisper)
   - Visibility timeout: 30 minutes
   - Dead-letter queue after 1 failure

**Message Format**:
```json
{
  "job_type": "repurpose_media",
  "creator_id": "uuid",
  "media_url": "s3://...",
  "priority": "high",
  "callback_url": "/api/repurpose/status/:job_id"
}
```

### 4.2 ECS Fargate Workers

**Task Definition**:
- **vCPU**: 2 (can be reduced for light jobs)
- **Memory**: 4 GB
- **Storage**: 40 GB ephemeral volume
- **Container Images**: 
  - FastAPI service image (shared)
  - Whisper worker image (for STT)
  - FFmpeg worker image (media processing)

**Autoscaling**:
- Min: 1 task
- Max: 10 tasks
- Target: SQS queue depth > 2 messages per task

**Workflow**:
1. Pull message from SQS (Long polling, 20s timeout)
2. Process task (FFmpeg, Whisper, API calls)
3. Store results in S3 + RDS
4. Delete message from queue (acknowledge success)
5. On failure: Push to dead-letter queue, log to CloudWatch

---

## 5. External API Integrations

### 5.1 Search & Trend APIs (Tiered)

**Hierarchy**:
```
Primary:   Tavily Search API
           ↓ (if rate limited or fails)
Secondary: Exa API
           ↓
Tertiary:  Firecrawl (for deep content)
           ↓
Fallback:  Serper / SerpAPI
```

| API | Purpose | Model | Cost |
|-----|---------|-------|------|
| **Tavily** | Real-time trends, viral signals, Reddit/Twitter integration | Freemium (1M calls/mo free) | $5/100k calls |
| **Exa** | Semantic + intent search, higher quality results | Freemium | Contact sales |
| **Firecrawl** | Full-page scraping, Markdown extraction | $0.25/1k pages | Usage-based |
| **Serper** | Broad SERP coverage, fallback search | Free tier (100 queries/mo) | $0.01/query |

### 5.2 Content & Analytics APIs

| Service | Purpose |
|---------|---------|
| **Apify** | Instagram/YouTube scraping (follows, engagement, profile data) |
| **OpenAI Embeddings** | Generate style + content embeddings (model: `text-embedding-3-small`) |
| **Anthropic Claude** | Optional: Deeper content reasoning (for refinement suggestions) |

### 5.3 Infrastructure & Monitoring

| Service | Purpose |
|---------|---------|
| **AWS CloudWatch** | Logs, metrics, dashboards |
| **Prometheus** | Metrics collection (Fargate tasks export metrics) |
| **Sentry** | Error tracking + alerts |
| **SNS** | Alerts for critical failures |

---

## 6. Security Model

### 6.1 Authentication & Authorization

**JWT Flow**:
```
1. POST /api/auth/login { email, password }
   ↓
2. Backend: Hash password + check against DB
   ↓
3. Response:
   {
     "access_token": "eyJhbGc...",
     "refresh_token": "eyJhbGc...",
     "expires_in": 3600
   }

4. Client: Store refresh_token in httpOnly cookie, access_token in memory
5. Subsequent requests: Authorization: Bearer {access_token}
6. On expiry: POST /api/auth/refresh { refresh_token } → new access_token
```

**Token Structure** (access):
```json
{
  "sub": "creator_id",
  "email": "creator@example.com",
  "role": "creator",
  "iat": 1234567890,
  "exp": 1234571490
}
```

**Refresh Token**:
- Stored in httpOnly, secure cookies
- Rotate on each refresh (optional: revoke old token)
- TTL: 7 days

### 6.2 Network Security

**VPC Architecture**:
```
┌─ Public Subnet ─────────────────────┐
│  NAT Gateway, ALB, CloudFront       │
└─────────────────────────────────────┘
              ↓
┌─ Private Subnet ────────────────────┐
│  ECS Fargate, RDS, ElastiCache     │
│  (no direct internet access)        │
└─────────────────────────────────────┘
```

**Security Groups**:
- **ALB SG**: Allow HTTP/HTTPS (80, 443) from 0.0.0.0/0
- **ECS SG**: Allow from ALB SG only (on 8000)
- **RDS SG**: Allow from ECS SG only (on 5432)
- **ElastiCache SG**: Allow from ECS SG only (on 6379)

**IAM Policies** (least privilege):
- **ECS Task Role**: S3 read/write (specific buckets), SQS consume, CloudWatch logs only
- **Lambda@Edge**: CloudWatch logs, S3 GetObject only
- **Workers**: S3 write (specific prefix), RDS INSERT/UPDATE only

### 6.3 Data Protection

- **In Transit**: TLS 1.2+ (ALB → ECS, RDS SSL, S3 HTTPS, ElastiCache encryption)
- **At Rest**: RDS encryption (KMS), S3 SSE-S3, ElastiCache encryption-at-rest
- **API Keys**: Stored in AWS Secrets Manager, rotated quarterly
- **PII**: No phone numbers, minimal email logging; use anonymized IDs in logs

### 6.4 Rate Limiting

```python
# Per creator, per endpoint
limiter = RateLimiter(key=creator_id, window_size=60)

GET /api/ideas/:id          → 100 req/min
POST /api/ideas/create      → 30 req/min
POST /api/repurpose/upload  → 5 req/hour
```

---

## 7. Frontend Architecture

### 7.1 Next.js Structure

```
frontend/
├── app/
│   ├── layout.tsx           # Root layout + providers
│   ├── dashboard/
│   │   ├── page.tsx         # Main dashboard
│   │   ├── kanban/
│   │   │   └── page.tsx     # Kanban board
│   │   ├── ideas/
│   │   │   ├── page.tsx     # Ideas list
│   │   │   └── [id]/        # Idea detail + editor
│   │   └── repurpose/
│   │       └── page.tsx     # Media repurposing tool
│   ├── onboarding/
│   │   └── page.tsx         # Instagram/YouTube sign-up
│   └── api/                 # API routes (Server Actions)
│
├── components/
│   ├── kanban/
│   │   ├── Board.tsx
│   │   ├── Column.tsx
│   │   └── Card.tsx
│   ├── editor/
│   │   ├── RichEditor.tsx   # Tiptap-based editor
│   │   └── SuggestionPanel.tsx
│   └── motivation/
│       └── MotivationOverlay.tsx
│
├── hooks/
│   ├── useAuth.ts
│   ├── useIdeas.ts
│   └── useMotivation.ts
│
├── lib/
│   ├── api.ts               # Fetch wrapper
│   └── utils.ts
│
└── styles/
    └── globals.css          # Tailwind
```

### 7.2 State Management

- **React Context**: Auth, user profile
- **React Query**: API caching, background sync
- **Zustand** (optional): Complex Kanban board state
- **Cookies**: JWT refresh token (httpOnly), session tracking

### 7.3 Rich Text Editor

**Library**: Tiptap (Vue/React wrapper around ProseMirror)

- **Features**: Bold, italic, lists, links, code blocks, collaborative cursors (optional)
- **AI Suggestions**: Overlay panel with refinement suggestions (read-only until creator clicks "Apply")
- **Autosave**: Save drafts to RDS every 30s

### 7.4 Real-time Updates

- **WebSocket** (optional, for live Kanban sync across tabs)
- **Polling** (fallback): Refresh Kanban state every 10s when board is active
- **Server-Sent Events** (SSE): Motivation alerts, background agent updates

---

## 8. LangGraph State Management

### 8.1 Graph Definition

```python
# Pseudocode: LangGraph workflow
from langgraph.graph import Graph

workflow = Graph()

# Add nodes (agents)
workflow.add_node("supervisor", supervisor_agent)
workflow.add_node("onboarding", onboarding_agent)
workflow.add_node("research", research_agent)
workflow.add_node("refine", refinement_agent)
workflow.add_node("repurpose", repurposing_agent)
workflow.add_node("motivate", motivation_agent)

# Add conditional edges (router logic)
workflow.add_conditional_edges(
    "supervisor",
    lambda state: state["route"],  # Decision: which agent to call
    {
        "onboarding": "onboarding",
        "idea_refinement": "research",
        "clip_generation": "repurpose",
        ...
    }
)

# Linear paths for multi-step flows
workflow.add_edge("research", "refine")
workflow.add_edge("refine", "supervisor")  # Loop back to router

# Motivate runs as overlay (no blocking)
workflow.add_edge(END, "motivate")

workflow.set_entry_point("supervisor")
workflow.set_exit_point("motivate")

# Compile with checkpoint storage
app = workflow.compile(checkpointer=PostgresCheckpointer(...))
```

### 8.2 State Schema

```python
from pydantic import BaseModel
from typing import Optional, List

class AgentState(BaseModel):
    creator_id: str
    request_type: str  # "onboarding", "idea_refinement", "repurpose"
    route: Optional[str]  # Which agent to invoke
    
    # Onboarding branch
    instagram_handle: Optional[str]
    creator_profile: Optional[dict]
    
    # Idea refinement branch
    raw_idea: Optional[str]
    trend_context: Optional[dict]
    refined_suggestions: Optional[List[dict]]
    
    # Repurposing branch
    media_url: Optional[str]
    transcription: Optional[str]
    generated_clips: Optional[List[dict]]
    
    # Motivation overlay
    motivation_message: Optional[str]
    
    # Metadata
    workflow_id: str
    checkpointed_at: datetime
    errors: List[str] = []
```

### 8.3 Checkpoint & Recovery

```sql
-- LangGraph persists state here
INSERT INTO agent_checkpoints (
  workflow_id, creator_id, current_agent, state_data, checkpoint_ts
) VALUES (
  'uuid', 'creator_id', 'research_agent', 
  '{"raw_idea": "...", "route": "refine"}', NOW()
) ON CONFLICT (workflow_id) DO UPDATE SET
  state_data = EXCLUDED.state_data,
  checkpoint_ts = NOW();
```

**Recovery**:
- If ECS task dies mid-workflow, SQS message goes to DLQ
- Admin/operator reviews DLQ messages
- Resubmit with checkpoint ID → resume from last saved state
- No data loss, creator can re-trigger if needed

---

## 9. Deployment Architecture

### 9.1 Infrastructure as Code (SST)

**SST Stack** (TypeScript):

```typescript
// sst.config.ts
export default {
  config(_input) {
    return {
      name: "aiforskill",
      region: "us-east-1",
    };
  },
  stacks(app) {
    app.stack(function Network(stack) {
      // VPC, subnets, NAT gateway
    });
    
    app.stack(function Database(stack) {
      // RDS PostgreSQL, ElastiCache, S3 buckets
    });
    
    app.stack(function Backend(stack) {
      // ECS Fargate service, ALB
    });
    
    app.stack(function Frontend(stack) {
      // Next.js on Lambda + CloudFront
    });
  },
};
```

### 9.2 CI/CD Pipeline

**GitHub Actions**:

```yaml
# .github/workflows/deploy.yml
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build & test backend
        run: |
          cd backend
          pip install -r requirements.txt
          pytest
          docker build -t backend:${{ github.sha }} .
      
      - name: Build frontend
        run: |
          cd frontend
          npm ci
          npm run build
      
      - name: Deploy to AWS
        run: npx sst deploy --stage prod
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
```

### 9.3 Monitoring & Observability

**CloudWatch Dashboards**:
- ECS task CPU/memory/errors
- RDS latency, connections, replica lag
- SQS queue depth, processing time
- Lambda cold starts, duration

**Alerts** (SNS → Slack):
- Agent workflow fails
- RDS connection pool saturated
- SQS DLQ receives messages
- API response time > 2 sec
- FFmpeg processing fails

**Distributed Tracing** (X-Ray):
- Frontend → ALB → FastAPI → LangGraph → Database/APIs
- Identify bottlenecks in agent workflows

---

## 10. Scaling & Performance

### 10.1 Load Balancing

**Horizontal Scaling**:
- **ALB**: Route traffic across 2-10 ECS tasks
- **Database**: Read replicas for heavy analytics queries
- **Cache**: Redis Cluster mode for distributed caching

**Vertical Scaling**:
- ECS task vCPU/memory adjustable without downtime (rolling update)
- RDS instance size upgradable during maintenance window

### 10.2 Caching Strategy

| Layer | Strategy |
|-------|----------|
| **CDN** | CloudFront: Static assets cached 1 day, HTML with Cache-Control: 5 min |
| **API Response** | Redis: Idea suggestions cached 1 hour, creator profile 12 hours |
| **Database** | Query caching via pgBouncer connection pooler |
| **Vector Search** | Embedding cache in Redis for frequently accessed profiles |

### 10.3 Query Optimization

- **pgvector Index**: HNSW (Hierarchical Navigable Small World) for fast similarity search
- **Prepared Statements**: Prevent SQL injection + improve parsing
- **Batch Operations**: Bulk inserts for clips, embeddings
- **Query Timeouts**: 5s max for critical paths, 30s for long-running reports

---

## 11. Development Roadmap

### Phase 1 (Core Functionality - 8 weeks)
- Creator onboarding with Instagram profile analysis
- Text-based idea input with basic refinement capabilities
- Kanban board implementation with drag-and-drop functionality
- Fundamental motivational messaging system

### Phase 2 (Enhanced Capabilities - 12 weeks)
- Comprehensive rich text editing interface
- Advanced trend research with multi-API integration
- Long-form content repurposing with FFmpeg and Whisper
- Performance analytics and post-mortem dashboard

### Phase 3 (Scale and Expansion - 16 weeks)
- Real-time collaborative editing with WebSocket synchronization
- Personalized agent training with creator-specific embeddings
- Monetization framework with tiered subscription models
- Mobile companion application development

---

## 12. Technical Reference

### Environment Variables

**Backend**:
```bash
DATABASE_URL=postgresql://...
OPENAI_API_KEY=sk-...
TAVILY_API_KEY=...
EXA_API_KEY=...
APIFY_API_KEY=...
JWT_SECRET=long_random_string
AWS_BUCKET_NAME=aiforskill-media
S3_REGION=us-east-1
SENTRY_DSN=https://...
REDIS_URL=redis://...
```

**Frontend**:
```bash
NEXT_PUBLIC_API_URL=https://api.aiforskill.com
NEXT_PUBLIC_APP_URL=https://app.aiforskill.com
NEXT_PUBLIC_SENTRY_DSN=...
```

### Docker Images

```dockerfile
# Backend Dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```dockerfile
# Whisper Worker
FROM python:3.11-slim
RUN apt-get update && apt-get install -y ffmpeg && rm -rf /var/lib/apt/lists/*
WORKDIR /app
RUN pip install openai-whisper boto3
COPY worker.py .
CMD ["python", "worker.py"]
```

### Database Migrations (Alembic)

```bash
# Create new migration
alembic revision --autogenerate -m "Add ideas table"

# Apply migrations
alembic upgrade head

# Rollback
alembic downgrade -1
```

---

**End of Technical Design Document**

