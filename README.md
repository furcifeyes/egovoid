<img src="photo_2025-12-24_00-16-57.jpg" alt="EgoVoid" width="360">

# EgoVoid

**A chat that asks uncomfortable questions instead of giving comforting answers.**
Live: [egovoid.vercel.app](https://egovoid.vercel.app) · interface in Italian

Most assistants agree with you. EgoVoid does the opposite: one short observation, then one or two concrete questions about what you actually did, felt or avoided. Three sentences at most.

> EgoVoid is not therapy and does not diagnose anything. It does not replace a psychologist or a doctor.

## What it does

- **Conversation with a strict format.** The system prompt sets tone, length, focus of the questions and words to avoid, with worked examples.
- **Sessions** that are saved, renamed and reopened, anonymously or with an account.
- **The "fascicolo"**, a written report on the patterns that emerged in a conversation, which can be saved and read again.

## How it is built

Next.js and TypeScript, Supabase for accounts and history, Gemini through a server-side route so that the model key never reaches the browser.

Worth a look: [`src/app/api/gemini/route.ts`](src/app/api/gemini/route.ts), where the prompt works as a specification: identity, answer structure, allowed and forbidden wording, examples.

## Run it

```bash
npm install
cp .env.example .env.local   # Supabase URL and public key, Gemini key
npm run dev
```

[`SETUP_GUIDE.md`](SETUP_GUIDE.md) covers the database, [`DEPLOYMENT_VERCEL.md`](DEPLOYMENT_VERCEL.md) the deployment.

## Status

Personal project, December 2025 to March 2026.
