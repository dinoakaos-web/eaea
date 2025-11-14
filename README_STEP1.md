Enabula Step 1 - Project Skeleton (Next.js 14 + Tailwind)

This archive contains the initial project scaffold for Enabula:
- Next.js 14 app directory structure
- Tailwind + PostCSS config
- Prisma schema (SQLite)
- Basic pages: /, /feed, /studio, /moodboards
- API route placeholders: /api/health, /api/chat, /api/upload
- .env.example (place your keys there)
- Scripts: npm run dev, build, start

How to run:
1. unzip this package
2. cd into the folder
3. cp .env.example .env  (and fill your OPENAI_API_KEY etc)
4. npm install
5. npx prisma generate
6. npx prisma migrate dev --name init
7. npm run dev
Open http://localhost:3000

Next: I'll add real OpenAI integration, image generation connectors, UI components and the feed/moodboard features.


Module 2 added: OpenAI integration routes (app/api/openai/*) for chat, image generation and analysis.


Module 3 added: Provider integration placeholders for Banana, Flux, Stability, Replicate, HuggingFace and OpenRouter.
Each route checks for the provider env var and returns a mock payload. Fill in real API calls in these route files.


Module 4 added: Unified /api/generate router, Flux/OpenAI/Stability drivers, GeneratorPanel UI in Studio.
