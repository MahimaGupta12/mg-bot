# MG-Bot 🤖

MG-Bot is a modern, AI-powered chatbot web application built using Next.js 14, Clerk Authentication, and OpenAI/Gemini integrations. It supports markdown, persistent chat history, and beautiful UI with TailwindCSS and Ant Design.

## 🚀 Features

- Real-time AI chat
- Gemini/OpenAI API integration
- Markdown response support
- Clerk-based user authentication
- MongoDB chat history
- Shareable messages
- Responsive UI with Tailwind & Ant Design

## 🛠️ Tech Stack

- **Frontend**: Next.js 14, React 18, Tailwind CSS
- **Auth**: Clerk
- **AI**: OpenAI & Google Gemini
- **Database**: MongoDB (Mongoose)
- **State**: Zustand
- **Others**: Zod, Lucide-react, React Markdown

## 🧠 Setup Instructions

```bash
# Clone this repository
git clone https://github.com/your-username/mg-bot.git
cd mg-bot

# Install dependencies
npm install

# Add environment variables
cp .env.example .env.local
# Edit .env.local with your own keys

# Run the app
npm run dev
