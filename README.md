# ClarityBot 🤖 – Simplify Dense Text with AI

**[Run the interactive demo ↗](https://myriamlmiii.github.io/myriamlmiii/#clarity)** · [Experiment index](https://github.com/myriamlmiii/myriamlmiii/blob/main/PROJECTS.md)

What changes when you explain a technical idea to a beginner? A local phrase dictionary replaces jargon and counts the edits. The original application routes requests through an API. This example sends nothing to an external model.

Have you ever read something so complicated you wondered if it was written by a time-traveling alien physicist?  
That’s why I built **ClarityBot** — a tool that simplifies dense, technical text into clearer language without dumbing it down.

🎥 Demo video: [Watch on YouTube](https://youtu.be/spmew1MUUtM)

---

## ✨ Features
- Paste any confusing text  
- Select clarity level (e.g., “keep technical” → “beginner friendly”)  
- Get a clear, accurate explanation in seconds  
- Built with **UX-first design** to minimize noise and friction  

---

## 🔧 Tech Stack
- **Frontend:** Next.js (React, TailwindCSS)  
- **Backend:** Node.js + API routes  
- **AI / NLP:** Transformers, HuggingFace models, OpenRouter LLMs  
- **Other:** Vercel (deployment), REST APIs  

---

## 📊 Why It Matters
- 60% of internet users struggle with complex content (Pew Research)  
- Professionals lose **3+ hours/week** decoding jargon  
- No tool today bridges **clarity + precision** — until now  

---

## 🧠 Lessons Learned
- ⚠️ Mistral’s API burns tokens like a rocket engine  
- ⚠️ Every “Simplify” button hides 47 edge cases  
- ✅ UX is **removing 90% of the clutter**, not adding features  

---

## Run locally

```bash
git clone https://github.com/myriamlmiii/clarity-bot.git
cd clarity-bot
npm install
```

Create `.env.local` in the project root. The [simplification API](pages/api/simplify.js) reads the OpenRouter key on the server.

```dotenv
OPENROUTER_API_KEY=your_key_here
```

Start the development server with `npm run dev`, then open [localhost:3000](http://localhost:3000). Try the same passage at two reading levels and compare the results.

## 🚀 Roadmap
- 🌍 Add support for multiple languages  
- 🧩 Chrome extension (“Simplify this page”)  
- 📄 Export simplified text as PDF/Markdown  

---

## 📚 References
- HuggingFace Transformers  
- OpenRouter LLM APIs  
- Pew Research Center (2023). *User struggles with online information density*  
