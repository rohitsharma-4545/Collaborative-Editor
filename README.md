# Collaborative Editor

A real-time collaborative document editor built using Next.js, TypeScript & Liveblocks.

## Project Features

- Real-time multi-user editing
- Live cursors and presence
- BlockNote rich-text editor
- Comment system with threads
- Document versioning and history
- Rename documents
- Role and access management
- Theme system (light/dark)
- Optimized state updates and performance improvements
- API routes using Next.js route handlers
- PostgreSQL database via Prisma

## Tech Stack

- **Next.js 15**
- **React**
- **TypeScript**
- **BlockNote Editor**
- **Tailwind CSS**

### Real-Time Features:
- Liveblocks presence
- Liveblocks storage
- Comments and notifications

## Project Structure

```plaintext
src/
  app/
    documents/        # Document pages and routing
    api/              # REST API endpoints
  components/         # UI components
  features/           # Editor, collaboration, comments, cursors
  lib/                # Utilities, configs, logging
  styles/             # Global styles
Setup Instructions
1. Clone the repository:
bash
Copy code
git clone "https://github.com/rohitsharma-4545/Collaborative-Editor.git"
cd Collaborative-Editor
2. Install dependencies:
bash
Copy code
npm install
3. Set up environment variables (.env):
Create a .env file and add the following environment variables:

env
Copy code
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="<public>"
CLERK_SECRET_KEY="<secret>"
LIVEBLOCKS_SECRET_KEY="<secret>"
LIVEBLOCKS_PUBLIC_KEY="<public>"
4. Start the development server:
bash
Copy code
npm run dev
API Endpoints
GET /api/documents – Fetch all documents

POST /api/documents – Create a new document

PATCH /api/documents/[id] – Update or rename a document
