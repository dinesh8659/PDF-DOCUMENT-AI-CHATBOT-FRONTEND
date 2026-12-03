# PDF Document AI Chatbot: Frontend

The Next.js frontend for the PDF Document AI Chatbot. Upload a document and ask questions about it. It pairs with the [backend](https://github.com/dinesh8659/PDF-DOCUMENT-AI-CHATBOT-BACKEND), which handles PDF parsing, embedding, and retrieval.

## Stack

Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS

## Run locally

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The backend should be running on its default port, and its `ALLOWED_ORIGINS` setting should include `http://localhost:3000`.

## Project structure

```
app/
  layout.tsx     root layout and fonts
  page.tsx       project overview page
  globals.css
  favicon.ico
```

## Screenshots

See `screenshot1.png` to `screenshot3.png` in the repo root.
