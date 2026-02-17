# Sphere Guide (دليل إسفير الرقمي)

An interactive digital guide for the Sphere Handbook (Humanitarian Charter and Minimum Standards in Humanitarian Response).

## Features
- 🌍 **Bilingual**: Full support for Arabic and English.
- 🤖 **AI Chatbot**: Context-aware assistant to answer questions about humanitarian standards.
- 🧮 **Standards Calculator**: Tools to calculate requirements for water, sanitation, and shelter.
- 📱 **Responsive Design**: Works on mobile, tablet, and desktop.

## Deployment to Vercel (Recommended)

This project is built with Next.js and is optimized for Vercel.

1. Push this code to **GitHub**.
2. Go to [Vercel.com](https://vercel.com) and "Add New Project".
3. Import your GitHub repository.
4. **Important**: Add the Environment Variables in Vercel Project Settings:
   - `GROQ_API_KEY`: Your API Key for the AI.
   - `CHAT_MODEL_NAME`: (Optional) e.g. `llama3-70b-8192`.

## Local Development

1. Install dependencies:
   ```bash
   npm install
   ```
2. Run the development server:
   ```bash
   npm run dev
   ```
3. Open [http://localhost:3000](http://localhost:3000).
