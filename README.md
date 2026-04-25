💘 Tinder-AI — Frontend

Built by Saransh Padmaker | React.js • Vite • Tailwind CSS • JavaScript

📌 About The Project
This is the frontend of the Tinder-AI application — a full-stack AI-powered dating app. The UI allows users to browse AI-generated profiles, swipe through matches, and engage in real-time AI-powered conversations powered by GPT-4 on the backend.

🔗 Backend Repository: tinder-ai-app


✨ Features

💅 Modern UI — Clean, responsive Tinder-like interface built with Tailwind CSS
🔄 Profile Swiping — Browse through AI-generated user profiles seamlessly
💬 AI Chat Interface — Real-time chat UI connecting to GPT-4 powered backend chatbots
⚡ Fast Performance — Powered by Vite for lightning-fast dev and build experience
📱 Fully Responsive — Works smoothly across desktop and mobile screens


🛠️ Tech Stack
LayerTechnologyFrameworkReact.jsBuild ToolViteStylingTailwind CSSLanguageJavaScriptLintingESLint

🏗️ Project Structure
├── public/                   # Static assets
├── src/
│   ├── components/           # Reusable UI components (Cards, Chat, Navbar)
│   ├── pages/                # App pages (Home, Match, Chat)
│   ├── services/             # API calls to Spring Boot backend
│   └── App.jsx               # Root component
├── index.html                # Entry HTML file
├── vite.config.js            # Vite configuration
├── tailwind.config.js        # Tailwind configuration
└── package.json              # Dependencies

🚀 Getting Started
Prerequisites

Node.js 18+
npm or yarn
Backend running at http://localhost:8080 → tinder-ai-app

Installation & Setup
bash# Clone the repository
git clone https://github.com/saransh123p/tinder-ai-frontend.git
cd tinder-ai-frontend

# Install dependencies
npm install

# Start the development server
npm run dev
The app will be available at http://localhost:5173
Build for Production
bashnpm run build

🔗 Backend Integration
This frontend connects to the Tinder-AI Spring Boot backend for all data and AI features:
FeatureBackend EndpointFetch ProfilesGET /api/profilesGenerate AI ProfilePOST /api/profiles/generateSend Chat MessagePOST /api/chat/{profileId}Get Chat HistoryGET /api/chat/{profileId}/history
Make sure the backend is running before starting the frontend.

💡 Key Learnings
Working on this frontend helped me understand:

Component Architecture — Structuring reusable React components for a card-based UI
API Integration — Connecting React frontend to Spring Boot REST APIs cleanly
Tailwind CSS — Building responsive layouts rapidly with utility-first CSS
Vite — Leveraging modern build tooling for faster development cycles
State Management — Managing chat and profile state across components with React hooks


🙋‍♂️ Author
Saransh Padmaker
📧 saransh123p@gmail.com
🔗 LinkedIn
💻 GitHub

📄 License
This project is open source and available under the MIT License.
