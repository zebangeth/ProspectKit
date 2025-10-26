# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a RAG (Retrieval-Augmented Generation) chatbot built with the Vercel AI SDK. It demonstrates a knowledge base system where users can store information and the AI agent retrieves relevant context using vector embeddings before answering questions.

**Stack**: Next.js 14 (App Router) + Vercel AI SDK + OpenAI + Drizzle ORM + Postgres with pgvector

## Development Commands

### Starting Development
```bash
npm run dev          # Auto-migrates DB, then starts Next.js dev server
npm run build        # Build for production
npm start            # Start production server
npm run lint         # Run ESLint
```

### Database Commands
```bash
npm run db:auto-migrate    # Run migrations automatically (runs on dev/install)
npm run db:generate        # Generate migration files from schema changes
npm run db:migrate         # Run migrations manually
npm run db:push            # Push schema changes directly to DB
npm run db:studio          # Open Drizzle Studio UI to view/edit data
npm run db:check           # Check for schema issues
npm run db:pull            # Introspect existing database schema
npm run db:drop            # Drop migration files
```

## Architecture Overview

### RAG Implementation Flow

1. **Knowledge Storage** (`addResource` tool):
   - User provides content to store
   - Content is saved to `resources` table (lib/db/schema/resources.ts:8)
   - Content is chunked by sentence (lib/ai/embedding.ts:9)
   - Each chunk is embedded using OpenAI's text-embedding-ada-002
   - Embeddings stored in `embeddings` table with HNSW index (lib/db/schema/embeddings.ts:5)

2. **Knowledge Retrieval** (`getInformation` tool):
   - User query is embedded (lib/ai/embedding.ts:27)
   - Cosine similarity search finds top 4 relevant chunks (threshold: 0.5) (lib/ai/embedding.ts:36)
   - Results are returned to the LLM as context
   - GPT-4 generates response based only on retrieved context

### Key Components

**AI Chat Endpoint** (`app/api/chat/route.ts`):
- Uses Vercel AI SDK's `streamText` with tool calling
- Two tools: `addResource` (stores knowledge) and `getInformation` (retrieves knowledge)
- System prompt restricts responses to knowledge base only
- Stops after 5 steps to prevent infinite loops

**Embedding System** (`lib/ai/embedding.ts`):
- `generateChunks`: Splits text by sentences (period delimiter)
- `generateEmbeddings`: Batch embeds chunks (1536 dimensions)
- `generateEmbedding`: Single embedding for queries
- `findRelevantContent`: Cosine similarity search with Drizzle ORM

**Database Schema**:
- `resources`: Stores original content with timestamps
- `embeddings`: Stores chunks + vector embeddings (1536 dims) with foreign key to resources
- HNSW index on embeddings for fast similarity search
- Cascade delete: deleting resource removes its embeddings

**Auto-Migration** (`lib/db/auto-migrate.ts`):
- Runs automatically before dev server starts (package.json:6)
- Runs on `postinstall` hook (package.json:18)
- Ensures database schema is always up-to-date

### Environment Configuration

Environment variables are validated using `@t3-oss/env-nextjs` (lib/env.mjs).

Required variables:
- `DATABASE_URL`: Postgres connection string (must include pgvector support)
- `OPENAI_API_KEY`: OpenAI API key (accessed via AI SDK, not in env.mjs)

### Important Implementation Details

**Chunking Strategy**: Text is split by periods into sentences. This is a simple approach suitable for small knowledge bases. For production, consider semantic chunking or fixed-size chunks with overlap.

**Similarity Threshold**: Only embeddings with >0.5 cosine similarity are retrieved (lib/ai/embedding.ts:45). Adjust this threshold based on your precision/recall requirements.

**ID Generation**: Uses nanoid for primary keys (lib/utils.ts - customized to remove dashes).

**Server Actions**: Resource creation uses Next.js Server Actions marked with 'use server' (lib/actions/resources.ts:1).

**UI Pattern**: Chat interface uses AI SDK's `useChat` hook (app/page.tsx:3) which handles message state and streaming. Tool calls are displayed inline with their inputs.

## Database Workflow

When modifying database schema:

1. Update schema files in `lib/db/schema/`
2. Run `npm run db:generate` to create migration file
3. Run `npm run db:migrate` to apply (or just run `npm run dev` which auto-migrates)
4. Use `npm run db:studio` to verify changes visually

For quick prototyping, use `npm run db:push` to push schema changes directly without generating migration files.

## Adding New RAG Capabilities

To add new tools or capabilities:

1. Define tool in `app/api/chat/route.ts` tools object
2. Add corresponding server action in `lib/actions/`
3. Create/modify database schema if needed in `lib/db/schema/`
4. Update UI in `app/page.tsx` to handle new tool types (see lines 21-31 for examples)

## Notable Configuration

- Database migrations are stored in `lib/db/migrations/`
- Drizzle config: `drizzle.config.ts` points to schema and migration folders
- OpenAI model: GPT-4o for chat (app/api/chat/route.ts:20)
- OpenAI embeddings: text-embedding-ada-002 (lib/ai/embedding.ts:7)
- Max request duration: 30 seconds (app/api/chat/route.ts:14)
