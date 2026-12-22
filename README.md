# DuskGuard
### Get home through the fog. Someone is looking out for you.

**A winter commute companion built to make travelling alone feel a little less uncertain.**

DuskGuard is a personal safety companion designed for people travelling alone in difficult winter conditions — when fog reduces visibility, darkness makes familiar routes feel unfamiliar, and the people waiting at home have no easy way of knowing whether the journey is going as planned.

It brings environmental awareness, journey check-ins, location updates, and an in-app emergency workflow into one experience. Travellers can share their journey with a trusted contact, stay accountable through scheduled check-ins, and raise a help request when they need assistance.

The idea is straightforward: **a journey should not become a guessing game for the person travelling or the person waiting.**

---

## The problem we're addressing

A routine commute can become more challenging when weather and visibility deteriorate. Yet most safety tools are reactive: someone has to notice a problem, make a call, or manually ask for help.

There is also a gap between sharing a location and actually managing a journey. A location pin alone does not tell a trusted contact whether someone has checked in, whether their journey is overdue, or whether they have explicitly requested help.

DuskGuard approaches this as a journey-management problem rather than simply another location-sharing application.

## What DuskGuard does

### 1. Environmental awareness

DuskGuard retrieves current weather information and evaluates conditions that may make a journey more difficult.

Its winter caution score considers:

- Fog conditions
- Precipitation and snowfall
- Wind speed and gusts
- Low temperatures
- Daylight and darkness

The score is designed to make environmental conditions easier to understand, rather than present an unexplained warning.

### 2. Journey creation and sharing

Travellers can create a journey by specifying their starting point and destination, with an option to provide trusted-contact information.

Journey information is maintained by the backend so that the application can track its current state.

### 3. Location updates

The application supports submitting the traveller's latest coordinates during an active journey.

This allows the application to retain the most recently reported location rather than relying on a static starting point.

### 4. Scheduled check-ins

DuskGuard introduces a simple accountability mechanism:

- The traveller checks in during the journey.
- The check-in deadline can be extended when needed.
- The backend evaluates whether a check-in is overdue.
- If the deadline passes, the application can identify when escalation is required.

A missed check-in is treated as a reason to seek confirmation, not automatic proof that someone is in danger.

### 5. In-app help and escalation

A traveller can explicitly request help without waiting for the normal check-in process.

The backend records the request and updates the journey's escalation state. This provides a clear application-level event that can be surfaced to the trusted-contact interface.

**Our design principle:** emergency state transitions are controlled by deterministic backend logic. An AI model is not responsible for deciding whether an emergency exists.

---

## How it works

```text
     TRAVELLER & TRUSTED CONTACT
                 |
                 v
         DUSKGUARD FRONTEND (React)
        (Firebase Hosting / Vite)
                 |
                 v
        FIREBASE CLOUD FUNCTIONS v2
          (Express REST API)                
                 |
                 |
        +--------------------+---------------------+
        |                    |                     |
        v                    v                     v
     WEATHER               JOURNEY             CHECK-IN &
    ASSESSMENT              LOGIC              ESCALATION
        |                     |                   |
  +------+------+             +---------+---------+
  |             |                       |
  v             v                       v
OPEN-METEO    GEMINI              CLOUD FIRESTORE
 API       3.5 FLASH LITE           (journeys DB)
                 |                       |
                 +-----------+-----------+
                             |
                             V
                  JOURNEY STATE & AI BRIEFINGS
               (Route Briefing & Incident Summary)
 
```

The frontend communicates with a serverless API. The backend handles journey operations, check-in validation, location updates, and escalation state transitions. 

The weather assessment is retrieved separately through Open-Meteo.

---

## Technology stack


| Layer | Technology |
|---|---|
| Backend runtime | Node.js 22 |
| Serverless compute | Firebase Cloud Functions v2 |
| API routing | Express.js REST API on Cloud Functions |
| Database | Cloud Firestore (`journeys` collection) |
| AI safety & incident briefings | Google Gemini (`gemini-3.5-flash-lite` via `@google/genai`) |
| Local emulation | Firebase Local Emulator Suite (with automatic in-memory fallback) |
| Weather data | Open-Meteo API |
| Frontend | React + Vite Web Application (Firebase Hosting) |

The backend is structured around a modular Express REST API on Firebase Cloud Functions, with journey state and persistence managed through Cloud Firestore operations and real-time route/incident briefings powered by Google Gemini.

## Backend API

The current backend exposes the following endpoints:

| Method | Endpoint | Responsibility |
|---|---|---|
| `GET` | `/health` | API health check |
| `GET` | `/weather` | Retrieve weather assessment |
| `POST` | `/journeys` | Create a journey |
| `GET` | `/journeys/{journey_id}` | Retrieve journey details |
| `PATCH` | `/journeys/{journey_id}/location` | Update latest location |
| `POST` | `/journeys/{journey_id}/checkin` | Submit a check-in |
| `POST` | `/journeys/{journey_id}/extend-checkin` | Extend check-in deadline |
| `GET` | `/journeys/{journey_id}/status` | Evaluate journey status |
| `POST` | `/journeys/{journey_id}/request-help` | Record an immediate help request |
| `POST` | `/journeys/{journey_id}/escalate` | Record escalation |
| `POST` | `/journeys/{journey_id}/complete` | Complete a journey |
| `POST` | `/journeys/{journey_id}/cancel` | Cancel a journey |

Weather requests use latitude and longitude:

`GET /weather?latitude=17.3850&longitude=78.4867`

---

## Engineering decisions

We made several deliberate choices while building the MVP.

**Explicit help requests take priority.** A traveller should be able to request help directly rather than having to wait for a missed check-in.

**A missed check-in is not a danger prediction.** The backend distinguishes an overdue journey from an explicitly requested emergency.

**Weather scores should be explainable.** The caution score uses identifiable environmental factors instead of presenting an opaque number as a safety prediction.

**Location should have context.** The application stores the latest submitted coordinates, making the freshness of location information important.

**The backend owns journey state.** Check-in, completion, and escalation transitions are handled through API logic rather than relying exclusively on frontend behaviour.

These decisions shaped the MVP more than adding features simply for the sake of a longer feature list.

---

## Running the backend locally

### Prerequisites

- Node.js 22
- npm
- Firebase CLI (`firebase-tools`)
- Google AI Studio API Key (Gemini `gemini-3.5-flash-lite`)
- Java JDK 25+ *(optional — only required if running the local Cloud Firestore Emulator; otherwise Cloud Functions automatically uses an in-memory store for local development)*

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd DuskGuard
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure local development credentials

For local AWS emulation, configure dummy credentials in PowerShell:

```powershell
Configure your Gemini API key and Firestore collection in `firebase-backend/functions/.env` (copy from `.env.example`):

```env
GEMINI_API_KEY=your_google_ai_studio_api_key
FIRESTORE_COLLECTION=journeys
```

### 4. Install backend dependencies

```bash
cd firebase-backend/functions
npm install

### 5. Build the backend

```bash
cd firebase-backend
npx firebase-tools emulators:start --only functions --project duskguard-local
```

### 6. Start the local API

```bash
cd firebase-backend
npx firebase-tools emulators:start --only functions --project duskguard-local

  
curl (http://127.0.0.1:5001/duskguard-local/us-central1/api/health)
```

The health endpoint should return the service status and storage information.

---

## Project structure

```text
## Project structure

```text
DuskGuard-Google/
│
├── duskguard-frontend/          # React + Vite web application
│   └── src/
│       ├── pages/               # Home, PlanJourney, Assessment, Dashboard, ContactDashboard
│       └── services/            # REST API client for Firebase Functions
│
├── firebase-backend/
│   ├── firebase.json            # Firebase Hosting & Functions emulator config
│   ├── firestore.rules          # Cloud Firestore security rules
│   └── functions/
│       ├── .env.example         # Environment variable template
│       ├── package.json         # Backend dependencies (@google/genai, express, firebase-admin)
│       └── src/
│           ├── index.js         # Firebase Cloud Functions v2 Express API
│           ├── gemini.js        # Gemini 3.5 Flash Lite safety briefing & incident summary generator
│           ├── journeys.js      # Journey lifecycle, check-in, & escalation logic (Firestore + local fallback)
│           └── weather.js       # Open-Meteo real-time weather & 0–12 caution scorer
│
├── .gitignore
└── README.md

```

---

## Current scope and limitations

We believe a technical project is stronger when its boundaries are as clear as its capabilities.

DuskGuard is currently a hackathon MVP. Its implementation has the following limitations:

- **Local infrastructure:** The demonstrated backend runs on the Firebase Local Emulator Suite (with an automatic in-memory fallback when the Firestore Emulator is not running). It is not yet deployed as a production Google Cloud / Firebase project.
- **Location tracking:** Location updates depend on the frontend submitting coordinates. Continuous background GPS tracking is not guaranteed.
- **Automated scheduling:** The current backend evaluates check-in status through API requests; a production Cloud Scheduler background job is not configured.
- **External notifications:** Help requests and escalations are recorded in the application and summarized by Gemini (`gemini-3.5-flash-lite`). SMS and voice delivery are not integrated.
- **AI fallback:** When `GEMINI_API_KEY` is unset or rate-limited, route briefings and incident summaries fall back to deterministic offline summaries.
- **Security:** Production Firebase Authentication, authorization, and trusted-contact access controls remain future work.
- **Weather scoring:** The caution score is a transparent heuristic, not a clinically or statistically validated measure of personal danger. Visibility is not directly measured by the current weather endpoint.

These are important next steps for taking the prototype towards a production-ready service.

## What's next

Our next priorities are:

- Secure traveller and trusted-contact authentication via Firebase Authentication.
- Reliable background location updates with explicit consent.
- Automated check-in monitoring and escalation using Cloud Scheduler and Cloud Functions.
- SMS and voice notification integrations (e.g., Twilio) alongside Gemini incident briefings.
- Production Firebase Hosting, Cloud Functions, and Cloud Firestore deployment with Cloud Logging and monitoring.
- Stronger privacy, retention, and data-deletion controls.

---

*DuskGuard — Get home through the fog. Someone is looking out for you.*
