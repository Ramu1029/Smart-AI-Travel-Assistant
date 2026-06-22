# AI Driven Smart Travel Assistance

Welcome to the **AI Driven Smart Travel Assistance** — an intelligent travel planning platform that combines modern web technologies and generative AI to create personalized itineraries, surface hotel offers, visualize trips on maps, and provide a context-aware travel assistant.

## Project overview

- Goal: Help users plan trips quickly by generating personalized day-by-day itineraries, suggesting hotels and activities, and providing route visualizations and budgeting analytics.
- Primary users: leisure travelers and trip planners looking for quick, adaptive travel suggestions and booking assistance.

## 🌟 Features

- **AI-Driven Itineraries:** Generates interactive, personalized itineraries using Google Gemini (GenAI).
- **Real-Time Hotel Integration:** Searches and suggests hotel offers via the Amadeus API.
- **Secure (Simulated) Payments:** Stripe integration for booking intents in test mode.
- **User Accounts & History:** Email/password registration with session cookies and persisted trip history in SQLite.
- **Travel Dashboard & Analytics:** Visual spending and trip summaries with Recharts.
- **Interactive Maps:** Destination and route visualizations using React-Leaflet.
- **Context-Aware AI Chatbot:** An AI assistant that understands the active travel plan and responds with plan-aware suggestions.

## Chosen tech stack (and rationale)

- Frontend: React 19 + Vite — fast DX and modern bundling for reactive UI.
- Styling: Tailwind CSS — utility-first, easy to iterate on responsive layouts.
- Maps: React-Leaflet + Leaflet — lightweight and well-supported for interactive maps.
- Charts: Recharts — simple, React-friendly charting for analytics.
- Backend: Node.js + Express — lightweight, easy to integrate with external APIs and JS frontend.
- Database: SQLite — zero-config local persistence suitable for prototyping and demos.
- AI: Google Gemini (GenAI) — strong general-purpose text and instruction-following model used to generate itineraries and conversational responses.

Rationale: The stack prioritizes fast development, easy local setup, and good developer ergonomics. SQLite is chosen for simplicity; for production a managed DB (Postgres) would be preferable.

## Setup instructions

Local

1. Clone and install:
```bash
git clone <repository_url>
cd smart-ai-travel-assistant
npm install
```

2. Create `.env` in project root with keys (example):
```env
# Google Gemini API Key
API_KEY=your_gemini_api_key_here

# Stripe Secret Key (Test Mode)
STRIPE_SECRET_KEY=sk_test_your_key_here

# Amadeus API Credentials
VITE_AMADEUS_CLIENT_ID=your_amadeus_client_id
VITE_AMADEUS_CLIENT_SECRET=your_amadeus_client_secret

NODE_ENV=development
```

3. Start dev servers (frontend + backend):
```bash
npm run dev
```

4. Open the frontend at `http://localhost:5173` and backend API at `http://localhost:3001`.

Deployed

- The project can be deployed to providers like Render, Vercel (frontend) + Render/Heroku (backend). Ensure environment variables are set in the deployment environment and update CORS/origin settings on the backend. A demo is available at:

Live Link :  https://ai-driven-smart-travel-assistance.onrender.com/

## High-level architecture

- Client (React + Vite): UI components, map rendering, and client-side calls to the backend and external public APIs.
- Backend (Express): Auth endpoints, session management (HttpOnly cookies), database access (SQLite), Stripe intent creation, and server-side calls to protected APIs like Gemini and Amadeus when API keys must be kept secret.
- External services: Google Gemini for AI generation; Amadeus for hotel data; Stripe for payment intents.

Sequence examples:
- User requests itinerary → Frontend sends parameters to backend → Backend calls Gemini (or calls from frontend via secure proxy) → Backend returns structured itinerary → Frontend renders itinerary and map.

## Authentication and authorization approach

- Authentication: Email/password sign-up and login. Sessions are managed with HttpOnly cookies (session tokens) to protect against XSS.
- Authorization: Per-user data isolation is enforced server-side — users can only access their own trips. Protected endpoints validate session tokens before DB access.
- Trade-offs: Uses cookie-based sessions for simplicity and to avoid storing JWTs in localStorage. For cross-origin deployments, set secure cookie flags and proper SameSite settings.

## AI agent design and purpose

- Purpose: Provide contextual travel planning and natural-language assistance (Q&A, itinerary edits, packing suggestions, route optimization).
- Design: The AI agent (Gemini) receives a structured context payload that may include user preferences, selected dates, itinerary items, and nearby POIs. The system prompts the model to return structured JSON for easier parsing (day-by-day activities, times, locations) as well as natural-language explanations.
- Safety: The backend validates and sanitizes model outputs before rendering (e.g., checking for required fields).

## Creative / custom feature

- Context-Aware AI Chatbot tied to an active itinerary: Unlike a generic chatbot, this assistant is plan-aware — it can suggest adjustments that keep the plan consistent (time, distance, opening hours) and recommend hotels or transit options based on the itinerary. It also updates the itinerary and map visualization interactively when the user accepts changes.

## Key design decisions and trade-offs

- Keep AI generation server-side for key operations to protect API keys and allow output sanitization (trade-off: added server latency).
- Use SQLite for simplicity (trade-off: not horizontally scalable — swap to Postgres for production).
- Cookie-based sessions for better XSS protections vs. the stateless convenience of JWTs.
- Rely on third-party APIs (Gemini/Amadeus/Stripe) to accelerate feature delivery; this increases external dependency and potential cost.

## Known limitations

- Not production hardened: input validation, rate limiting, and full security audits are minimal.
- SQLite file storage is not suitable for multi-instance deployments.
- Error handling for partial failures (e.g., Amadeus down) is basic and can be improved with retries and fallbacks.
- AI-generated itineraries may require human review for accuracy, timing feasibility, and appropriateness.

## Project structure (quick)

- `/components`: React UI components.
- `/services`: API wrappers for Gemini, Amadeus, and backend interactions.
- `server.js`: Express server and route handlers.
- `App.jsx` / `index.jsx`: React entry points.

---

If you want, I can also:
- Add a short Deployment checklist for Render/Vercel, or
- Expand the Auth section with cookie attributes and example code.

