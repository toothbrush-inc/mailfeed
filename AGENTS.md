# AGENTS.md

This file provides guidance to AI coding agents working in this repository. `CLAUDE.md` only imports it, so edit this file.

## Project Overview

MailFeed is a Next.js application that reads self-sent Gmail emails, extracts links, fetches and analyzes content with Google Gemini AI, and displays a curated reading feed with summaries, categorization, and reading time estimates.

## Essential Commands

```bash
npm run dev          # Start development server at http://localhost:3000
npm run build        # Create production build
npm start            # Run production server
npm run lint         # Run ESLint (see note below)
npx prisma dev       # Start local Prisma Postgres and apply migrations
npx prisma generate  # Generate Prisma client after schema changes
npx prisma studio    # Open Prisma Studio to view/edit data
```

**Note on linting**: Do NOT run `npm run lint` or `npx tsc --noEmit` unless explicitly requested. These commands are slow and consume many tokens. TypeScript errors will surface during `npm run dev` or `npm run build` if needed.

## Technology Stack

- **Framework**: Next.js 16.1 with App Router
- **Database**: PostgreSQL with Prisma ORM
- **Auth**: NextAuth.js v5 with Google OAuth (Gmail read scope)
- **AI**: Google Gemini API (`@google/genai` package)
- **UI**: React 19, Tailwind CSS v4, shadcn/ui components
- **Data Fetching**: SWR for client-side state

## Architecture

### Directory Structure
```
app/
├── (auth)/login/          # Login page (public)
├── (dashboard)/           # Protected dashboard routes
│   ├── feed/              # Main feed page
│   ├── media/             # Videos, podcasts, books and games among the links
│   └── settings/          # User settings
├── api/
│   ├── auth/[...nextauth]/ # NextAuth route handler
│   ├── sync/              # POST: Trigger email sync
│   ├── links/             # GET: List links with filters
│   └── categories/        # GET: List categories
components/
├── ui/                    # shadcn/ui components
├── feed/                  # Feed display components
├── sync/                  # Sync button
└── layout/                # Header, sidebar
hooks/                     # SWR hooks (use-links, use-sync, use-categories)
lib/
├── prisma.ts              # Prisma client singleton
├── gmail.ts               # Gmail API integration
├── link-extractor.ts      # URL extraction from HTML
├── media.ts               # Which links are a video, podcast, book or game
├── post-context.ts        # Quoted post and uploaded video of a post on X
├── media-lookup.ts        # Finds the video, podcast episode or books a post or page points at
├── catalogs.ts            # Apple Podcasts and Open Library searches for the lookup
├── show-notes.ts          # A podcast episode's show notes and their links, from the show's feed
├── content-fetcher.ts     # Page fetching with Readability
├── analysis.ts            # AI analysis (BAML, baml_src/link.baml)
└── utils.ts               # cn() utility from shadcn
```

### Key Files
- `auth.ts` - NextAuth configuration with Google OAuth + Gmail scope
- `proxy.ts` - Route protection for dashboard pages (Next.js 16 proxy convention)
- `prisma/schema.prisma` - Database schema (User, Email, Link, Category)

### Data Flow
1. User clicks "Sync Emails" → `POST /api/sync`
2. Fetch self-sent emails from Gmail API (`from:me to:me`)
3. Extract links from email content
4. Fetch each URL with Mozilla Readability for article parsing
5. Analyze with Gemini AI (summary, key points, category, tags, scores)
6. Store in PostgreSQL, display in feed

### Database Models
- **User**: NextAuth user with `lastSyncAt`
- **Email**: Gmail messages (gmailId, subject, content)
- **Link**: Extracted URLs with AI analysis fields:
  - `aiSummary`, `aiKeyPoints[]`, `aiCategory`, `aiTags[]`
  - `worthinessScore`, `uniquenessScore`, `isHighlighted`
  - `fetchStatus` enum: PENDING, FETCHING, FETCHED, ANALYZING, COMPLETED, FAILED, PAYWALL_DETECTED
- **Category**: For grouping links

## Environment Variables

Required in `.env`:
```
DATABASE_URL="..."           # PostgreSQL connection string
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="..."        # Generate with: openssl rand -base64 32
GOOGLE_CLIENT_ID="..."       # Google OAuth client ID
GOOGLE_CLIENT_SECRET="..."   # Google OAuth client secret
GEMINI_API_KEY="..."         # Google AI Studio API key
```

## Google Cloud Setup

1. Create project in Google Cloud Console
2. Enable Gmail API
3. Create OAuth 2.0 credentials (Web application)
4. Add redirect URI: `http://localhost:3000/api/auth/callback/google`
5. Configure OAuth consent screen with `gmail.readonly` scope
6. Get Gemini API key from Google AI Studio

## Documentation

### Sync Workflow Documentation

**IMPORTANT**: When modifying any of the sync workflow files, update `docs/sync-workflow.md` to reflect the changes.

The sync workflow decision tree documents the complete email → link → AI processing pipeline. Key files that require documentation updates when changed:

| File | What to update in docs |
|------|------------------------|
| `app/api/sync/route.ts` | Main flow, parallel processing, pagination |
| `lib/gmail.ts` | Gmail API integration, batch fetching |
| `lib/link-extractor.ts`, `lib/clean-url.ts` | Link extraction logic, the clean form of an address (which parameters are tracking) |
| `lib/content-fetcher.ts` | Content fetching decision tree, paywall detection |
| `lib/ai-html-parser.ts` | AI fallback path |
| `lib/process-nested-links.ts`, `lib/nested-link.ts`, `lib/nested-link-extractor.ts` | Nested links processing, which links in a post are kept |
| `lib/post-context.ts` | Post context from X (quoted post, uploaded video) |
| `lib/media-lookup.ts`, `lib/catalogs.ts`, `lib/show-notes.ts`, `baml_src/lookup.baml` | Media lookup: the video, podcast episode and books a post or page points at without linking, and the links in an episode's show notes |
| `lib/media.ts`, `lib/media-list.ts`, `lib/media-rescan.ts` | Media links (video, podcast, book, game rules; Media page; rescan) |
| `lib/analysis.ts`, `baml_src/link.baml` | AI analysis output fields |

See `docs/sync-workflow.md` for the complete decision tree diagram.
