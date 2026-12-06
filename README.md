Daymark – AI-Powered Personal Assistant

Your Personal Chief of Staff for Everyday Life

Daymark is an AI-powered personal assistant designed to simplify everyday administrative tasks. It helps users understand incoming messages, organise their schedules, identify important tasks and prepare actions for review through a single platform.

🌟 Project Overview

Managing emails, appointments, bills and everyday responsibilities can become complicated. Daymark brings these activities together and uses AI to help users make sense of their information and decide what needs attention.

✨ Key Features

1. Daily Briefing

- Provides an overview of daily activities.
- Organises important information and pending tasks.
- Helps users identify what needs attention.

2. Ask Daymark – AI Assistant

- Allows users to interact using natural-language requests.
- Understands requests using available user context.
- Generates helpful responses and proposed tasks.

3. Mail Intelligence

- Analyses incoming emails and notices.
- Extracts important facts and deadlines.
- Identifies possible refunds, bill changes and scheduling opportunities.
- Prepares draft responses for user review.

4. Calendar Intelligence

- Analyses upcoming calendar events.
- Identifies scheduling conflicts and tight time gaps.
- Suggests suitable available time windows.
- Can prepare proposed calendar holds for approval.

5. Approval Management

- Organises proposed actions in an approval queue.
- Allows users to review, edit, approve, reject or snooze tasks.
- Keeps users in control of important decisions.

6. Privacy & Access Controls

- Provides controls for email and calendar access.
- Supports different permission levels.
- Requires explicit approval for consequential external actions.

🛠️ Technology Stack

- Frontend: React, TypeScript, Vite
- Backend: Node.js, Express.js
- AI Integration: Google Gemini API (@google/genai)
- Styling: Tailwind CSS
- Icons: Lucide React
- Motion: Motion

⚙️ AI Integration

Daymark uses Google Gemini for three main AI workflows:

- Email and notice analysis
- Calendar and schedule analysis
- Natural-language assistant requests

The backend provides dedicated API endpoints for these workflows.

🔐 User Control & Safety

Daymark follows an approval-first approach.

- The assistant does not claim to have sent emails or transferred money.
- External actions are prepared for user review.
- Important actions require explicit user approval.
- Access to email and calendar analysis can be paused.

🚀 Getting Started

Prerequisites

- Node.js
- npm
- Google Gemini API key

Installation

git clone https://github.com/nishiundru/daymark-assistant.git
cd daymark-assistant
npm install

Environment Setup

Create a ".env" file in the project root:

GEMINI_API_KEY=your_gemini_api_key
PORT=3000

Keep your API key private. Never upload your ".env" file to GitHub.

Run the Application

npm run dev

Build the Project

npm run build

🌐 Live Demo

Live Website:
https://nishiundru.github.io/daymark-assistant/?tab=briefing

GitHub Repository:
https://github.com/nishiundru/daymark-assistant

🎯 Project Goal

Our goal is to make everyday administration simpler, smarter and more organised through AI assistance while ensuring that users remain in control of their information and decisions.

---

Daymark – Less administrative stress. More control over your day.
