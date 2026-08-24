# Yukti - AI Chat Assistant

An AI-powered chat application built with Next.js, assistant-ui, and Google Gemini.

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Set up environment variables

Copy the example env file and add your Google Generative AI API key:

```bash
cp .env.example .env.local
```

Edit `.env.local` and replace the placeholder with your actual API key:

```
GOOGLE_GENERATIVE_AI_API_KEY=your-actual-api-key
```

Get your API key from [Google AI Studio](https://aistudio.google.com/apikey).

### 3. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the app.

## Deploy to Vercel

1. Push your code to GitHub
2. Go to [vercel.com/new](https://vercel.com/new) and import your repository
3. In **Environment Variables**, add:
   - `GOOGLE_GENERATIVE_AI_API_KEY` = your API key
4. Click **Deploy**

Every push to `main` will auto-deploy. Pull requests get preview URLs.

## Tech Stack

- Next.js 16
- React 19
- assistant-ui
- Google Gemini AI
- Tailwind CSS v4
