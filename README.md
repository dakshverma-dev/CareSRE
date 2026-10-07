# CareSRE

**An outpatient visit, from registration to the doctor's queue.**

CareSRE is a hospital workflow prototype that brings patient intake, document analysis, triage suggestions, QR slips, and queue visibility into one application. Built for the GDG Vertex AI Hackathon.

[Open demo](https://gdg-virid.vercel.app) · [Source tour](#source-tour) · [Run locally](#run-locally)

## The workflow

| Patient | Doctor | Administrator |
| --- | --- | --- |
| Register symptoms and medical history, attach documents, receive a QR slip | Review the department queue and update consultation status | Inspect queue counts, operational suggestions, and unresolved alerts |

The six workflow modules handle intake, triage, document analysis, queue prediction, clinical alerts, and administration. Gemini is used for symptom and document interpretation; the application also contains deterministic fallback behavior.

## How it is built

```text
Patient registration + optional document
                  |
         Intake and AI analysis
                  |
      Priority + department suggestion
                  |
         In-memory patient record
            /             \
       QR slip        Doctor / admin views
```

The triage module validates the AI response before using it. If a key is absent or a model request fails, it falls back to keyword-based priority and department selection. Document analysis reports that analysis is unavailable when it cannot complete.

## Run locally

Use Node.js 20 or later and npm.

```bash
git clone https://github.com/dakshverma-dev/CareSRE.git
cd CareSRE
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). The registration and rule-based triage path can be explored without a model key.

For model-backed triage and document analysis, create a `.env.local` file:

```env
GEMINI_API_KEY=your_gemini_api_key
```

The current code requests `gemini-1.5-flash`. Live AI behavior depends on the provider accepting that model and the key; failures use the documented fallbacks.

## Five-minute walkthrough

1. Open the patient portal and register a fictional patient.
2. Review the suggested department and priority.
3. Inspect the generated OPD slip and QR code.
4. Open the doctor portal and change the consultation status.
5. Open the admin view to inspect counts and alerts.

## Source tour

| File or directory | Responsibility |
| --- | --- |
| [Patient form](src/components/PatientForm.jsx) | Registration and document input |
| [Patient creation route](src/app/api/patient/create/route.ts) | Orchestrates the intake workflow |
| [Workflow modules](src/lib/agents) | Triage, analysis, alerts, prediction, and administration |
| [Store](src/lib/store.ts) | Patient records, alerts, and queue counters |
| [Doctor view](src/app/doctor/page.jsx) | Queue and consultation actions |
| [Admin view](src/app/admin/page.jsx) | Operational overview |

**Stack:** Next.js 15, React 19, Gemini SDK, custom CSS, and qrcode.react.

## Current scope

This is a hackathon prototype. Records live in process memory and are lost when the server restarts; authentication and durable storage remain future work. AI priority suggestions have not been clinically validated. Explore the demo with fictional data.

The existing [implementation backlog](TODO.txt) and [earlier Firebase notes](README_FIREBASE.md) document the next steps and the prior storage direction.
