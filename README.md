# Sehat Sahulat · صحت سہولت

**Understand your lab report in simple English and Urdu.**

Sehat Sahulat helps patients in Pakistan make sense of their lab reports. Upload a photo of a report and get every value explained in plain English and Urdu, an urgency check, and a suggested doctor appointment. A built-in AI health mentor answers follow-up questions.

**Live app:** https://sehat-sahulat-three.vercel.app

---

## Features

- **Report upload**: upload a photo of a lab report (JPEG, PNG or WEBP)
- **Value extraction**: every test name, value, unit and reference range is pulled from the photo and flagged normal, high or low
- **Plain-language explanations**: each result is rewritten in everyday English and Urdu, with a practical next step
- **Urgency level and appointment suggestion**: tells the patient how soon to see a doctor and what kind
- **Sehat Mentor**: a chat assistant that explains medical terms in English, Urdu or Roman Urdu. It never diagnoses or prescribes, and it points to emergency care when symptoms sound serious.

## How it works

```
Lab report photo ──▶ POST /api/process (analysis backend: chained AI agents)
                          │
                          ▼
           extracted values · explanation · urgency · appointment
                          │
                          ▼
                 Sehat Sahulat web app (this repo)
                          │
          follow-up questions ──▶ /api/mentor ──▶ Groq (Llama 3.1)
```

## Tech stack

| Layer | Tools |
|-------|-------|
| Frontend | React, TanStack Start and Router, TanStack Query, Tailwind CSS, shadcn/ui |
| Server routes | TanStack Start server handlers (`src/routes/api/mentor.ts`) |
| AI | Groq API, `llama-3.1-8b-instant` |
| Hosting | Vercel |

## Getting started

```bash
git clone https://github.com/aminaahsan925/sehat-sahulat-.git
cd sehat-sahulat-
npm install
```

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_key              # powers the Sehat Mentor chat
VITE_API_BASE_URL=http://localhost:8000 # report-analysis backend
```

```bash
npm run dev
```

## Project structure

```
src/
  routes/
    index.tsx          upload and report results
    mentor.tsx         Sehat Mentor chat UI
    how-it-works.tsx   explainer page
    api/mentor.ts      server route that calls Groq
  components/          upload dropzone, badges, layout pieces
```

## Disclaimer

Sehat Sahulat gives educational guidance only. It is not a medical diagnosis. Always consult a qualified doctor.

---

Built by [Amina Abru](https://github.com/aminaahsan925)
