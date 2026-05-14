# AI IPL Akinator - Implementation Plan

The goal is to create a web-based "Akinator" game specifically for IPL (Indian Premier League) players. The app will use an AI model (like the Gemini API) to act as the Akinator, asking the user Yes/No/Don't Know questions to narrow down the IPL player the user is thinking of.

## User Review Required

> [!IMPORTANT]
> **AI Integration**: To make this a true "AI Akinator," I plan to use the **Google Gemini API** to generate intelligent questions and guess the player. This means the app will require a Gemini API key to run. Do you want me to proceed with the Gemini API approach, or would you prefer a hardcoded decision-tree approach (which requires a large manual dataset of players and attributes)?

> [!IMPORTANT]
> **Design**: The system prompt emphasizes a premium, highly-aesthetic design. I will use React with pure CSS (no Tailwind, per instructions) to create a beautiful, dark-mode glassmorphism UI with smooth micro-animations.

## Open Questions

1. **API Key Handling**: Should the application ask the user to input their Gemini API key on the home screen, or will you provide it via an environment variable?
2. **Framework**: I plan to use Vite + React to build this application. Does that work for you?
3. **Animations**: Do you have a preference for the style of animations or the color scheme (e.g., IPL theme, deep purple/gold, or dark glassy aesthetic)?

## Proposed Changes

### Web Application Setup

#### [NEW] `package.json`
- Initialize Vite React app.
- Add dependencies like `@google/generative-ai` for Gemini integration.

### Core Components

#### [NEW] `src/App.jsx`
- The main application entry point managing the state of the game (Start Screen, Question Screen, Result Screen).

#### [NEW] `src/services/ai.js`
- The Gemini API integration.
- Will manage the conversation history and enforce a system prompt that turns Gemini into an IPL expert akinator. The prompt will ensure Gemini outputs JSON with either a new Yes/No question or a final guess.

#### [NEW] `src/index.css`
- A premium CSS design system with variables for colors, typography (Inter/Outfit), and glassmorphism utilities.

#### [NEW] `src/components/QuestionCard.jsx`
- The animated card component that displays the current question and the answer buttons (Yes, No, Don't Know, Probably, Probably Not).

#### [NEW] `src/components/ResultCard.jsx`
- The screen shown when the Akinator makes a guess, displaying the player's name and allowing the user to confirm or deny.

## Verification Plan

### Automated Tests
- Build the Vite app using `npm run build` to ensure no compilation errors.
- Run `npm run dev` and ensure the dev server starts correctly.

### Manual Verification
- Provide a walkthrough for you to start the app, input a test API key, think of an IPL player (e.g., MS Dhoni or Virat Kohli), and play a round to ensure the AI asks relevant questions and guesses correctly.
