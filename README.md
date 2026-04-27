# NutriFlow AI - Context-Aware Food & Health Vault

NutriFlow AI is a context-aware food and health web application built for the Ideathon. It leverages local-first storage and AI to provide smart meal suggestions based on the ingredients you have on hand and environmental context.

## 🌟 Features

- **Smart Ingredient "Vibe-Check" (AI Fridge Clear-out)**: Input your available ingredients, and NutriFlow AI uses Google Gemini to generate a healthy recipe, estimate the glycemic load, and provide macro breakdowns.
- **Contextual Meal Planner**: Offers meal suggestions tailored to external factors, such as the current weather (simulated for the demo).
- **Privacy-First Health Vault**: Logs weight and BMI locally in the browser using PouchDB. All logs are securely encrypted using AES (`crypto-js`) before saving, ensuring sensitive data never leaves your device unencrypted.
- **Modern Health-Tech UI**: A premium, responsive design built with Tailwind CSS v4, featuring a "mint green" aesthetic and a dark mode.

## 🚀 Tech Stack

- **Frontend**: React.js (Vite), Tailwind CSS v4, Lucide-react (Icons)
- **Local Database**: PouchDB
- **Security**: AES Encryption via `crypto-js`
- **AI Integration**: Google Gen AI SDK (REST fallback) targeting `gemini-3.0-flash`

## 📦 Setup & Installation

1. **Clone the repository** (if applicable) and navigate to the project directory:
   ```bash
   cd "NutriFlow AI"
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure Environment Variables**:
   To enable the real AI feature, create a `.env` file in the root directory and add your Google Gemini API key:
   ```env
   VITE_GEMINI_API_KEY=your_gemini_api_key_here
   ```
   *(Note: If no API key is provided, the app will gracefully fall back to a simulated AI response for demonstration purposes).*

4. **Start the development server**:
   ```bash
   npm run dev
   ```

5. **Open your browser** and navigate to `http://localhost:5173` (or the port Vite provides).

## 🔒 Security Best Practices

This project demonstrates cyber-security best practices by implementing a **Local-First Health Vault**:
- Data (like Weight and BMI) is never sent to a cloud database.
- Before storing data in the local PouchDB instance, it is encrypted using `CryptoJS.AES`.
- Even if the browser's local storage is inspected, the data appears as an unreadable ciphertext.

## 🏆 The Hackathon Pitch (Winning Features)

- **Contextual Logic**: Our app doesn't just count calories; it understands the user's state. A meal that's perfect for a bodybuilder could be harmful to someone with a fever.
- **Zero-Lag Suggestions**: By using a local JSON reference library combined with Gemini's real-time reasoning, we provide instant "Smart Swaps" that are culturally relevant to Indian diets (like swapping Samosas for Roasted Chana).
- **Proactive Health**: Instead of just being a "log book," this is a "navigator." It intercepts poor choices and offers a better path forward in real-time using our Persona-Specific Smart Swap UI.

## 🛠️ Tasks Completed

Check `docs/tasks.md` for the full breakdown of the completed development phases.
