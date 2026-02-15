# AI For Skill – Intelligent Content Creation Platform

An AI-powered platform designed to assist YouTube and Instagram creators in enhancing their content creation workflow while preserving their authentic voice and preventing burnout.

## Vision

Existing AI content generation tools often produce generic, impersonal content that lacks authenticity. AI For Skill differentiates itself by serving as an intelligent co-pilot that understands and enhances a creator's unique style, behavior, and intentions. The platform enables creators to produce higher-quality content more efficiently while safeguarding against burnout through thoughtful design.

## Core Principles

- **Authenticity Preservation**: The system analyzes and maintains the creator's voice, tone, pacing, and stylistic elements
- **Intention-Centric Design**: Prioritizes the creator's intended message over algorithmic optimization
- **Human-in-the-Loop Control**: Maintains creator oversight with AI providing suggestions rather than autonomous generation
- **Burnout Prevention**: Implements positive reinforcement, break reminders, and mental health considerations
- **Trend-Aware Intelligence**: Leverages current trends while preserving the creator's unique identity

## Key Features

### 1. Intelligent Onboarding
- Integration with Instagram and YouTube handles
- Automated content analysis using Apify for recursive data collection
- Automatic identification of inspirations and role models
- Generation of personalized style profiles through voice embeddings
- Minimal user input required for maximum insight extraction

### 2. Content Ideation and Refinement
- Flexible input methods: Quick text entry or comprehensive editor interface
- Background AI agents for automated research on hooks, trends, and relevance
- Structural optimization suggestions for multi-part content series
- Voice preservation algorithms ensuring suggestions align with creator's communication style
- Deep web research capabilities for identifying relevant hooks and trending topics

### 3. Kanban Content Management
- Visual workflow tracking: Ideas → In Progress → Ready → Posted → Post-Mortem
- Drag-and-drop interface for content card management
- Automatic population from AI-refined ideas
- Comprehensive content lifecycle tracking from conceptualization to performance review

### 4. Post-Mortem Analytics
- Performance analysis utilizing Apify insights
- Identification of successful and unsuccessful content patterns
- AI-generated recommendations for future content optimization
- Longitudinal growth pattern analysis

### 5. Long-Form Content Repurposing
Automated conversion of podcasts and YouTube videos into short-form clips:
- Audio extraction using FFmpeg processing
- Transcription with timestamp generation via open-source Whisper model
- Intelligent clip identification for 20-30 second segments with viral potential
- Trend validation through web research for clip relevance assessment
- Automatic caption generation with emphasis on key terms
- Batch processing capabilities for multiple video sources

### 6. Motivational Support System
- Positive reinforcement mechanisms for progress celebration
- Activity pattern monitoring for burnout detection
- Strategic break recommendations for sustainable creation habits
- Supportive messaging focused on encouragement rather than pressure
- Content creation pause suggestions based on usage patterns

## Technology Architecture

### Frontend Layer
- **Framework**: Next.js 14+ with App Router, Server-Side Rendering, and Server Actions
- **Deployment**: AWS Lambda with CloudFront distribution via SST/OpenNext
- **Styling**: Tailwind CSS with shadcn/ui component library
- **State Management**: React Server Components with Context API
- **Editor**: Rich text editing capabilities using Tiptap or Lexical

### Backend Layer
- **API Framework**: FastAPI with Python 3.11+
- **Authentication**: JWT token implementation with refresh mechanisms
- **Deployment**: ECS Fargate with automatic scaling capabilities
- **Load Balancing**: Application Load Balancer for traffic distribution
- **Data Validation**: Pydantic model validation

### AI Agent Architecture
- **Orchestration**: LangGraph for stateful graph-based workflows with checkpointing and human-in-the-loop capabilities
- **Tool Integration**: LangChain for memory management and tool chaining
- **Agent Patterns**: Role-based agent design inspired by CrewAI with AutoGen collaboration patterns

**Multi-Agent System Components**:
- **Supervisor/Router Agent**: Central workflow dispatcher and coordination
- **Onboarding Agent**: Creator profile construction and style analysis
- **Research/Trend Agent**: Web scraping and trend analysis integration (Tavily, Exa, Firecrawl)
- **Refinement Agent**: Content enhancement with voice preservation
- **Repurposing Agent**: Long-form to short-form content processing pipeline
- **Motivation Agent**: Positive reinforcement and burnout prevention mechanisms

### Data Management Layer
- **Database**: PostgreSQL with AWS RDS deployment in private subnet
- **Vector Storage**: pgvector extension for embedding management
- **File Storage**: Amazon S3 for media files and generated clips with presigned URL access
- **Message Queue**: Amazon SQS for asynchronous job processing
- **Caching**: ElastiCache Redis for session management and rate limiting

### External Service Integrations
- **Primary Search**: Tavily Search API for real-time trend analysis
- **Semantic Search**: Exa API for intent-based deep relevance research
- **Web Scraping**: Firecrawl for comprehensive page content extraction
- **Social Data**: Apify for Instagram and YouTube data collection
- **Speech Processing**: OpenAI Whisper for audio transcription
- **Content Analysis**: FFmpeg for media processing operations

## Infrastructure and Deployment

### Cloud Infrastructure
- **Content Delivery**: CloudFront with Lambda@Edge for dynamic routing
- **DNS Management**: Route53 for domain configuration
- **Container Orchestration**: ECS Fargate for backend services
- **Database Services**: RDS PostgreSQL with automated backups
- **Storage Solutions**: S3 with lifecycle management
- **Caching Layer**: ElastiCache Redis with multi-AZ deployment

### Security Architecture
- **Network Security**: VPC with public and private subnet isolation
- **Access Control**: IAM with least-privilege policies
- **Data Protection**: TLS encryption for data in transit
- **Authentication**: JWT-based access control with secure token management

### Monitoring and Observability
- **Logging**: CloudWatch for comprehensive log aggregation
- **Metrics**: Prometheus for performance monitoring
- **Error Tracking**: Sentry for application error management
- **Alerting**: SNS for critical system notifications

## Acknowledgments

- LangChain and LangGraph teams for agent orchestration framework
- Tavily for real-time trend analysis capabilities
- OpenAI Whisper for speech-to-text processing
- All creators who provided inspiration for this platform

---

**Developed to empower creators while preserving their authentic voice.**
- **Fallback Search**: Serper/SerpAPI for broad search engine results coverage
- **Speech-to-Text**: OpenAI Whisper with local deployment capabilities
- **Social Data Collection**: Apify, ScrapingBee, and Playwright for social media data extraction

### Infrastructure Components
- **Cloud Platform**: AWS with VPC, IAM, CloudWatch, and SNS services
- **Content Delivery Network**: CloudFront for static asset delivery and edge caching
- **Domain Name System**: Route53 for DNS management
- **Monitoring Solutions**: CloudWatch, Prometheus, and Sentry for observability
- **Continuous Integration/Deployment**: GitHub Actions for automated pipelines
- **Infrastructure as Code**: SST (Serverless Stack) for infrastructure management

## Development Environment Setup

### System Requirements
- Node.js version 18 or higher
- Python version 3.11 or higher
- PostgreSQL version 15 or higher
- AWS account with appropriate service permissions
- API access credentials for integrated third-party services

### Local Development Environment

1. **Repository Configuration**:
   ```bash
   git clone <repository-url>
   cd aiforskill
   ```

2. **Frontend Development Setup**:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

3. **Backend Development Setup**:
   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   uvicorn main:app --reload --port 8000
   ```

4. **Database Configuration**:
   ```sql
   CREATE DATABASE aiforskill;
   CREATE EXTENSION vector;
   ```

5. **Database Migration**:
   ```bash
   alembic upgrade head
   ```

### Configuration Management

**Frontend Environment Variables** (`.env.local`):
```bash
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

**Backend Environment Variables** (`.env`):
```bash
DATABASE_URL=postgresql://user:password@localhost/aiforskill
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
EXA_API_KEY=your_exa_api_key
APIFY_API_KEY=your_apify_api_key
JWT_SECRET=your_jwt_secret_key
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
S3_BUCKET_NAME=your_s3_bucket_name
```

## Architecture Overview

### Edge Delivery Layer
- CloudFront distribution serving S3 static assets with Lambda@Edge integration
- Application Load Balancer routing to ECS Fargate containers
- LangGraph state machine with checkpoint recovery for agent orchestration
- Asynchronous processing via SQS to ECS workers for compute-intensive tasks

### Security and Scalability
- Virtual Private Cloud with private subnet isolation
- Transport Layer Security encryption for data transmission
- Identity and Access Management with least-privilege principles
- Auto-scaling groups with Redis caching and database read replicas

## Contributing Guidelines

The project welcomes contributions from the development community. Contributors should review the contribution guidelines before submitting changes.

1. Create a repository fork
2. Establish a feature branch (`git checkout -b feature/feature-description`)
3. Implement changes with comprehensive testing
4. Commit changes (`git commit -m 'Implement feature description'`)
5. Push to the feature branch (`git push origin feature/feature-description`)
6. Submit a Pull Request for review

## License Information

This project operates under the MIT License. Please refer to the LICENSE file for complete licensing terms.

## Acknowledgments

- LangChain and LangGraph development teams for agent orchestration capabilities
- Tavily for real-time trend analysis API services
- OpenAI Whisper for speech-to-text processing technology
- Content creators who provided inspiration for platform development
---
