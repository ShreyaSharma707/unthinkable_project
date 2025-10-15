# 🤖 AI Supa Helper

**AI Supa Helper** is an intelligent chatbot web application built using **React, TypeScript, Supabase, and Vite**.  
It provides an interactive conversational interface where users can communicate with an AI assistant capable of answering questions, providing suggestions, and performing helpful tasks — all in real time.

---

## 🌟 Features

- 💬 **AI-Powered Chatbot** — Communicate with an intelligent assistant in real-time.  
- 🔐 **Supabase Authentication** — Secure login and session handling for users.  
- 💾 **Chat Persistence** — Save and retrieve previous chat sessions from Supabase.  
- 🎨 **Tailwind CSS UI** — Fully responsive and modern interface with Tailwind CSS.  
- ⚡ **Vite + TypeScript** — Fast development and type-safe codebase.  
- 🧩 **Modular Structure** — Organized components, hooks, and integrations for scalability.

---

## 🛠️ Tech Stack

| Category | Technology |
|-----------|-------------|
| Frontend | React + TypeScript + Vite |
| Backend / Database | Supabase |
| Styling | Tailwind CSS |
| Hosting (Optional) | Vercel / Netlify |
| Version Control | Git + GitHub |

---
📂 Folder Structure

ai-supa-helper/
├── node_modules/
├── src/
│ ├── components/ # Reusable UI components
│ ├── hooks/ # Custom React hooks
│ ├── integrations/ # Supabase & AI API integrations
│ ├── lib/ # Utility functions and helpers
│ ├── pages/ # App pages
│ ├── App.tsx # Main React component
│ ├── main.tsx # Entry point file
│ ├── index.css # Global styling
│ └── vite-env.d.ts # TypeScript environment types
├── supabase/ # Supabase setup and config
├── .env # Environment variables
├── .gitignore
├── package.json
├── tailwind.config.ts
├── tsconfig.json
├── vite.config.ts
└── README.md
## ⚙️ Setup Instructions

Follow these steps to run the project locally:

### 1. Clone the Repository

git clone https://github.com/yourusername/ai-supa-helper.git
cd ai-supa-helper
2. Install Dependencies
npm install
3. Set Up Environment Variables
Create a .env file in the project root and add the following keys:

bash
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_OPENAI_API_KEY=your_openai_api_key
⚠️ Make sure not to share your API keys publicly.

4. Start the Development Server
npm run dev
Now open http://localhost:5173 in your browser to access the chatbot.

How It Works
The user logs in securely via Supabase Authentication.
The chat interface loads, allowing users to type messages.
The input is processed using AI (e.g., OpenAI API) to generate a smart response.
The conversation is stored and retrieved from Supabase for continuity.

🚀 Future Enhancements
🌙 Add light/dark mode toggle
🗣️ Integrate voice input/output features
📱 Develop a mobile-friendly version
🧍‍♂️ Introduce multiple chatbot personalities
📤 Allow users to export their chat history

