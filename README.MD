# AI For Skill – Intelligent Content Creation Platform

**An AI-powered platform that helps YouTube and Instagram creators enhance their content creation flow while preserving their authentic voice and preventing burnout.**

## 🎯 Vision

Most AI content tools generate generic, soulless content. AI For Skill is different — it's designed to **enhance** a creator's unique voice, not replace it. The platform acts as an intelligent co-pilot that understands your style, behavior, and intentions to help you create better content faster, while protecting you from burnout.

## 🌟 Core Philosophy

- **Preserve Authenticity** – No AI slop. The system learns your voice, tone, pacing, and style
- **Intention-First** – Focus on what you want to say, not what algorithms want
- **Human-in-the-Loop** – You're always in control; AI suggests, you decide
- **Burnout Prevention** – Positive reinforcement, break reminders, and mental health awareness
- **Trend-Aware Intelligence** – Leverage trends without losing your essence

## ✨ Key Features

### 1. Intelligent Onboarding
- Connect your Instagram/YouTube handle
- AI agents recursively analyze your content using Apify
- Identify your inspirations and idols automatically
- Build a personalized style profile (voice embeddings)
- Minimal questions asked, maximum insights gathered

### 2. Content Ideation & Refinement
- **Flexible Input**: Quick text box or full Google Docs-style editor
- **Background AI Agents**: Automatically research hooks, trends, and relevance
- **Structure Optimization**: Suggest multi-part series to increase engagement
- **Voice Preservation**: Every suggestion maintains YOUR way of speaking and acting
- **Web Research**: Deep scraping to find relevant hooks and trending topics

### 3. Kanban Content Board
- Visual workflow: **Ideas → In Progress → Ready → Posted → Post-Mortem**
- Drag-and-drop content cards
- Auto-populate from AI-refined ideas
- Track content lifecycle from concept to review

### 4. Post-Mortem Analytics
- Performance review using Apify insights
- Learn what worked and what didn't
- AI-powered recommendations for future content
- Track growth patterns over time

### 5. Long-Form Repurposing Tool
Convert podcasts and YouTube videos into viral short-form clips:
- **Audio Extraction**: FFmpeg-powered audio processing
- **Transcription**: Open-source Whisper model with timestamps
- **Intelligent Clipping**: AI agents find 20-30 second viral moments
- **Trend Scoring**: Web research to validate clip relevance
- **Auto-Captioning**: Generate captions with word emphasis
- **Batch Processing**: Handle multiple videos simultaneously

### 6. Motivational AI Layer
- **Positive Reinforcement**: Celebrate wins and progress
- **Burnout Detection**: Monitor activity patterns
- **Break Reminders**: Encourage healthy creation habits
- **Supportive Messaging**: "You're doing amazing!" not "Create more!"
- **Content Creation Pauses**: Suggest when to step back

## 🛠️ Technology Stack

### Frontend
- **Framework**: Next.js 14+ (App Router, SSR, Server Actions)
- **Deployment**: AWS Lambda + CloudFront via SST/OpenNext
- **Styling**: Tailwind CSS + shadcn/ui components
- **State Management**: React Server Components + Context
- **Editor**: Rich text editor (Tiptap/Lexical)

### Backend
- **API**: FastAPI (Python 3.11+)
- **Authentication**: JWT tokens with refresh mechanism
- **Deployment**: ECS Fargate with auto-scaling
- **Load Balancing**: Application Load Balancer
- **Validation**: Pydantic models

### AI Agent Architecture
- **Orchestration**: LangGraph (stateful graph, checkpoints, human-in-the-loop)
- **Tooling**: LangChain for memory and tool chaining
- **Patterns**: CrewAI-style roles + AutoGen collaboration patterns

**Multi-Agent System**:
- **Supervisor/Router**: Central dispatcher and workflow coordinator
- **Onboarding Agent**: Profile building and style extraction
- **Research/Trend Agent**: Web scraping and trend analysis (Tavily, Exa, Firecrawl)
- **Refinement Agent**: Content enhancement while preserving voice
- **Repurposing Agent**: Video-to-clips processing pipeline
- **Motivation Agent**: Positive reinforcement and burnout prevention

### Data Layer
- **Database**: PostgreSQL (AWS RDS, private subnet)
- **Vector Store**: pgvector extension for embeddings
- **Storage**: Amazon S3 (media files, clips, presigned URLs)
- **Queue**: Amazon SQS for async jobs
- **Cache**: ElastiCache Redis (sessions, rate limiting)

### External Services
- **Primary Search**: Tavily Search API (real-time trends)
- **Semantic Search**: Exa (intent-based deep relevance)
- **Web Scraping**: Firecrawl (full-page extraction)
- **Fallback Search**: Serper/SerpAPI (broad SERP coverage)
- **STT**: OpenAI Whisper (local deployment)
- **Social Scraping**: Apify/ScrapingBee/Playwright

### Infrastructure
- **Cloud**: AWS (VPC, IAM, CloudWatch, SNS)
- **CDN**: CloudFront for static assets and edge caching
- **DNS**: Route53
- **Monitoring**: CloudWatch, Prometheus, Sentry
- **CI/CD**: GitHub Actions
- **IaC**: SST (Serverless Stack) for infrastructure

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- Python 3.11+
- PostgreSQL 15+
- AWS Account (for deployment)
- API Keys: OpenAI, Tavily, Exa, Apify

### Local Development

```bash
# Clone repository
git clone <repository-url>
cd aiforskill

# Frontend setup
cd frontend
npm install
npm run dev

# Backend setup (in new terminal)
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000

# Database setup
psql -U postgres
CREATE DATABASE aiforskill;
CREATE EXTENSION vector;

# Run migrations
alembic upgrade head
```

### Environment Variables

**Frontend** (`.env.local`):
```bash
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

**Backend** (`.env`):
```bash
DATABASE_URL=postgresql://user:pass@localhost/aiforskill
OPENAI_API_KEY=your_key
TAVILY_API_KEY=your_key
EXA_API_KEY=your_key
APIFY_API_KEY=your_key
JWT_SECRET=your_secret
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
S3_BUCKET_NAME=your_bucket
```

## 📊 Architecture Highlights

- **Edge Delivery**: CloudFront → S3 static assets + Lambda@Edge
- **API Gateway**: ALB → ECS Fargate (FastAPI)
- **Agent Orchestration**: LangGraph state machine with checkpoint recovery
- **Async Processing**: SQS → ECS workers for heavy compute (FFmpeg, Whisper)
- **Security**: VPC, private subnets, TLS, least-privilege IAM
- **Scalability**: Auto-scaling groups, Redis caching, read replicas

## 🤝 Contributing

We welcome contributions! Please read our contributing guidelines before submitting PRs.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- LangChain/LangGraph team for agent orchestration framework
- Tavily for real-time trend search API
- OpenAI Whisper for speech-to-text
- All creators who inspired this platform

---

**Built with ❤️ for creators who refuse to compromise their authentic voice.**

> ⚠️ Full local setup requires API keys (Tavily, OpenAI/Anthropic/Groq, optional Exa/Serper/Firecrawl) and Postgres + pgvector.

## Project Status

- [ ] Onboarding flow + Instagram insight scraping
- [ ] Basic LangGraph supervisor + core agents
- [ ] Kanban board (real-time via WebSockets or polling)
- [ ] Voice/style embedding generation & retrieval
- [ ] Motivational overlay messages
- [ ] Podcast → short clips pipeline (audio → STT → clip scoring → captioning)
- [ ] Post-publish analytics integration

Feedback, feature ideas, and collaborators welcome!

```

### design.md

```markdown
# Creator Flow – Technical Design & Architecture

**Status:** Early conceptual / MVP planning phase  
**Date:** ~ February 2026

## High-Level Architecture

Browser
   ↓ HTTPS
CloudFront (CDN) + Route 53
   ↓ (edge SSR / static)
Next.js (Lambda via SST / OpenNext)
   ↔ JWT / session
Application Load Balancer
   ↓
FastAPI (ECS Fargate – autoscaling)
   → JWT validation • session mgmt • rate limiting
      ↓ triggers
LangGraph Supervisor / Router
   ├── Onboarding Agent
   ├── Research & Trend Agent ─┐
   ├── Refinement Agent       │ Tavily / Exa / Firecrawl / Serper
   ├── Repurposing Agent      │ Whisper (STT) • FFmpeg (clipping)
   └── Motivation Agent       └───────────────→ pgvector similarity
                                       ↓
                             PostgreSQL (RDS + pgvector)
                             • creator profiles
                             • style/tone embeddings
                             • Kanban state
                             • LangGraph checkpoints
                             • clip metadata
                                       ↕
                             Amazon S3
                             • raw media • generated clips
                             • presigned URLs
                                       ↕
                             SQS → ECS Fargate workers
                             (heavy: FFmpeg, Whisper, embedding)
```

## Layers & Responsibilities

### 1. Edge & Delivery
- **DNS** → Route 53
- **CDN & SSR** → CloudFront + Next.js (OpenNext / SST)
- **Assets** → S3 (images, fonts, static JS/CSS)

### 2. Frontend (Next.js)
- Dashboard + Auth ( Clerk / NextAuth / custom JWT )
- Rich text editor (Tiptap / Lexical / TipTap + AI suggestions)
- Kanban board (react-beautiful-dnd / dnd-kit + real-time)
- Repurposing UI (upload / URL → progress → clip previews)
- Motivational components (confetti, gentle toast messages, break modals)

### 3. Backend (FastAPI)
- REST + WebSocket endpoints
- Auth (JWT verification)
- Input validation & sanitation
- Async task triggering (SQS / background tasks)
- Presigned S3 URLs generation

### 4. AI Agent Layer – LangGraph (core differentiator)

Central **Supervisor / Router** node dispatches based on intent:

| Agent               | Primary Responsibility                              | Key Tools / Data Sources                              | Output Type                     |
|---------------------|------------------------------------------------------|-------------------------------------------------------|---------------------------------|
| Onboarding         | Instagram handle → profile + idols + style inference | Apify/ScrapingBee/Playwright → public posts/comments | Style embedding + JSON profile |
| Research/Trend     | Find current trends, viral hooks, topic relevance    | Tavily (primary) • Exa • Firecrawl • Serper           | Cited snippets + trend scores  |
| Refinement         | Enhance user idea → keep voice → suggest structure   | pgvector style retrieval + LLM chain                  | Refined script + parts         |
| Repurposing        | Long video/podcast → short trend-aligned clips      | Whisper timestamps → trend check → FFmpeg cut         | Clip list + captions + metadata|
| Motivation         | Monitor session → inject encouragement & rest nudges | Session stats + sentiment                             | Overlay messages / toasts      |

- **State** persisted in PostgreSQL via LangGraph checkpointer
- **Human-in-the-loop** via approval nodes (frontend pushes edits → graph resumes)
- Memory: combination of short-term conversation + long-term style embeddings

### 5. Data Layer
- **PostgreSQL + pgvector**
  - `creators` (id, handle, style_embedding vector(1536/3072/...), preferences JSONB)
  - `kanban_items` (creator_id, stage, content_jsonb, metadata)
  - `clips` (item_id, start_sec, end_sec, relevance_score, trend_keywords)
  - `checkpoints` (LangGraph state persistence)

### 6. Async / Heavy Processing
- **SQS queues**:
  - `media-download`
  - `audio-extraction`
  - `transcription`
  - `clip-generation`
  - `embedding`
- **ECS Fargate workers** (GPU when Whisper large model used)

### 7. Shared Infra
- VPC (public/private subnets)
- IAM roles (least privilege)
- ElastiCache Redis (caching, sessions, rate limits)
- CloudWatch + Sentry + Prometheus
- SNS for critical alerts

## Important Flows

1. **Onboarding**  
   Instagram handle → Onboarding Agent → store profile & embedding → welcome + motivation nudge

2. **New Idea → Refined Content**  
   User pastes rough idea → FastAPI → Supervisor → Research + Refinement Agents → return structured suggestion + motivational comment → Kanban card created

3. **Podcast Repurposing**  
   User submits URL → download to S3 → SQS → workers (FFmpeg audio extract → Whisper → timestamps) → Repurposing Agent scores segments → generates captioned clips → store metadata → presigned URLs to frontend

4. **Motivation Overlay**  
   Every agent response can include Motivation Agent output → frontend renders as toast / banner / confetti

## Open Decisions / Future

- LLM provider choice & prompt engineering strategy (Claude / GPT-4o / Grok / Llama-3.1?)
- Real-time trend freshness interval
- How aggressive vs conservative to be with clip extraction (false positives?)
- Post-publish analytics integration (YouTube API, Instagram Insights?)
- Multi-language support roadmap