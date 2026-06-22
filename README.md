# NexoraAI Customer Support Agent

A Next.js customer-support chat application with Retrieval-Augmented Generation (RAG), optional debugging sidebars, theme customization, and model selection. The app currently routes chat requests to Gemini by default and includes an Anthropic Claude route as an alternate backend.

![Application preview](tutorial/preview.png)

## Features

- AI chat interface built with Next.js, React, Tailwind CSS, and shadcn/ui-style components
- Gemini chat generation through `/api/chatGemini`
- Optional Anthropic Claude chat generation through `/api/chat`
- Amazon Bedrock Knowledge Bases retrieval for contextual answers
- Source history panel that shows retrieved knowledge-base snippets and match scores
- Assistant reasoning/debug panel with mood, category, and context-used indicators
- Suggested follow-up questions from the model response
- Human-agent redirection support when the model decides escalation is needed
- Light/dark mode and selectable color themes
- Configurable layout for full app, left-sidebar only, right-sidebar only, or chat-only mode

## Tech Stack

- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- Radix UI primitives
- Lucide React icons
- Google GenAI SDK
- Anthropic SDK
- AWS SDK for Bedrock Agent Runtime

## Project Structure

```text
app/
  api/
    chat/route.ts          Claude-backed chat API route
    chatGemini/route.ts    Gemini-backed chat API route used by the UI
  lib/
    utils.ts               Bedrock Knowledge Base retrieval helper
    customer_support_categories.json
  layout.tsx
  page.tsx
components/
  ChatArea.tsx             Main chat experience and model/KB selectors
  LeftSidebar.tsx          Assistant thinking/debug history
  RightSidebar.tsx         Knowledge-base source history
  TopNavBar.tsx            Logo, theme controls, external link
  ui/                      Shared UI primitives
config.ts                  Sidebar inclusion config from environment variables
styles/themes.js           Color theme definitions
tutorial/                  README screenshots
public/                    Logos and static assets
```

## Prerequisites

- Node.js `>=18.17.0`
- npm
- A Gemini API key for the default chat route
- AWS credentials with permission to call Amazon Bedrock Knowledge Bases
- An Amazon Bedrock Knowledge Base in the same region configured in `app/lib/utils.ts`
- Optional: an Anthropic API key if you want to use the Claude route

## Environment Variables

Create a `.env.local` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key
ANTHROPIC_API_KEY=your_anthropic_api_key
BAWS_ACCESS_KEY_ID=your_aws_access_key_id
BAWS_SECRET_ACCESS_KEY=your_aws_secret_access_key
NEXT_PUBLIC_INCLUDE_LEFT_SIDEBAR=true
NEXT_PUBLIC_INCLUDE_RIGHT_SIDEBAR=true
```

Notes:

- `GEMINI_API_KEY` is required for the current default UI flow because `ChatArea.tsx` posts to `/api/chatGemini`.
- `ANTHROPIC_API_KEY` is required only if you use `/api/chat`.
- The AWS variables are intentionally prefixed with `B` because Amplify does not allow environment variable names that start with `AWS`.
- The Bedrock region is currently hardcoded as `ap-southeast-2` in `app/lib/utils.ts`. Update that value if your knowledge base is in another region.

## Getting Started

Install dependencies:

```bash
npm install
```

Run the full development layout:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Available Scripts

```bash
npm run dev          # Full app with both sidebars
npm run build        # Production build with both sidebars
npm run start        # Start the production server after building
npm run lint         # Run Next.js linting

npm run dev:full     # Same as npm run dev
npm run dev:left     # Chat plus left debug sidebar
npm run dev:right    # Chat plus right knowledge-base sidebar
npm run dev:chat     # Chat only, no sidebars

npm run build:full   # Same as npm run build
npm run build:left   # Build with left sidebar only
npm run build:right  # Build with right sidebar only
npm run build:chat   # Build chat-only layout
```

## Configure Knowledge Bases

The UI knowledge-base dropdown is defined in `components/ChatArea.tsx`:

```ts
const knowledgeBases: KnowledgeBase[] = [
  { id: "WLDD1UWJOI", name: "knowledge-base-quick-start-ffqxs" },
];
```

Replace the sample ID and name with your own Bedrock Knowledge Base values. Add more entries to let users choose between multiple knowledge bases.

The retrieval helper is in `app/lib/utils.ts`. It calls `RetrieveCommand` from `@aws-sdk/client-bedrock-agent-runtime`, returns the retrieved context to the API route, and sends source metadata back to the UI through the `x-rag-sources` response header.

## Create an Amazon Bedrock Knowledge Base

1. Open the AWS Console and go to Amazon Bedrock.
2. In the side menu, choose **Knowledge bases**.
3. Create a new knowledge base.
4. Choose or create a service role.
5. Select a data source, such as Amazon S3.
6. Select your S3 bucket, folder, or document source.
7. Choose an embedding model, such as Titan Text Embeddings.
8. Create or choose a vector store.
9. Finish creation and sync/index your data source.
10. Copy the knowledge-base ID into `components/ChatArea.tsx`.

## Model Selection

The model dropdown is also configured in `components/ChatArea.tsx`:

```ts
const models: Model[] = [
  { id: "gemini-2.5-flash", name: "Gemini 2.5 Flash" },
  { id: "claude-3-haiku-20240307", name: "Claude 3 Haiku" },
  { id: "claude-haiku-4-5-20251001", name: "Claude 4.5 Haiku" },
  { id: "claude-3-5-sonnet-20240620", name: "Claude 3.5 Sonnet" },
];
```

By default, requests are sent to `/api/chatGemini`, so Gemini model IDs will work with the current UI path. If you want to use Claude models from the UI, update the fetch target in `ChatArea.tsx` from `/api/chatGemini` to `/api/chat` or add routing logic based on the selected model.

## Response Contract

Both API routes ask the model to return JSON in this shape:

```json
{
  "thinking": "Brief reasoning for the answer",
  "response": "Customer-facing answer",
  "user_mood": "positive|neutral|negative|curious|frustrated|confused",
  "suggested_questions": ["Question 1?", "Question 2?"],
  "debug": {
    "context_used": true
  },
  "matched_categories": ["billing", "technical"],
  "redirect_to_agent": {
    "should_redirect": false,
    "reason": "Optional reason"
  }
}
```

The client renders `response`, displays suggested questions, updates the left debug sidebar with `thinking`, and updates the right source sidebar when `debug.context_used` is true.

## UI Customization

- Edit `components/ChatArea.tsx` to change chat behavior, model options, and knowledge-base options.
- Edit `components/LeftSidebar.tsx` to customize assistant-thinking/debug history.
- Edit `components/RightSidebar.tsx` to customize source display.
- Edit `components/TopNavBar.tsx` to change branding, links, and theme controls.
- Edit `styles/themes.js` and `app/globals.css` to update visual themes.
- Edit `app/lib/customer_support_categories.json` to change support categories.

## Deploy With AWS Amplify

This repository includes `amplify.yml` for Amplify hosting:

```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - npm ci --cache .npm --prefer-offline
    build:
      commands:
        - npm run build
        - echo "ANTHROPIC_API_KEY=$ANTHROPIC_API_KEY" >> .env
        - echo "KNOWLEDGE_BASE_ID=$KNOWLEDGE_BASE_ID" >> .env
        - echo "BAWS_ACCESS_KEY_ID=$BAWS_ACCESS_KEY_ID" >> .env
        - echo "BAWS_SECRET_ACCESS_KEY=$BAWS_SECRET_ACCESS_KEY" >> .env
  artifacts:
    baseDirectory: .next
    files:
      - "**/*"
  cache:
    paths:
      - .next/cache/**/*
      - .npm/**/*
```

Before deploying, add the required environment variables in Amplify. If using Gemini as the default route, also add `GEMINI_API_KEY` to Amplify and include it in the build environment.

If Amplify creates a service role for the app, attach permissions that allow the app to call Bedrock Knowledge Bases. For quick prototypes, `AmazonBedrockFullAccess` works, but production deployments should use a narrower IAM policy.

## Security Notes

- Do not commit `.env.local` or secret keys.
- Use a least-privilege IAM policy for production.
- Review logging before production use. The API routes currently log request and debug information to the server console.
- Treat this app as a prototype until authentication, rate limiting, error monitoring, and production-grade secret management are added.

## License

No license file is currently included. Add one before distributing or using this project outside your organization.
