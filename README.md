# 📖 Study Gossip Buddy

An AI-powered study companion for students aged 10–17. Upload a PDF chapter or dive into Julius Caesar — explained as dramatic gossip, with riddle rounds, XP rewards, and iconic punchlines.

## 🚀 Deploy to Vercel

See the step-by-step guide below, or check the main instructions document.

## 📁 Project Structure

```
study-gossip-buddy/
├── index.html        ← Main app (frontend)
├── api/
│   └── claude.js     ← Serverless API proxy (keeps your API key safe)
├── vercel.json       ← Vercel routing config
├── package.json
├── .gitignore
└── README.md
```

## 🔑 Environment Variable

In Vercel dashboard, set:
- **Name:** `CLAUDE_API_KEY`
- **Value:** Your Anthropic API key (starts with `sk-ant-...`)

## ⚠️ Important

Never commit your API key to GitHub. It is stored safely as a Vercel environment variable and only used server-side in `api/claude.js`.
