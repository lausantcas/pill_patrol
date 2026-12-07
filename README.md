# 💊 Pill Patrol

**More than reminders, get to know your meds.**

Most medication apps work like alarm clocks: they tell you *when* to take something, but not *what it actually is*. Pill Patrol is a medication and health tracker that helps you understand your medication and how it may affect your health, with typical dosing intervals, food and alcohol guidance, and potential drug interactions. It also includes **MedBot**, an AI assistant powered by the Google Gemini API for general medication questions.



**Live site:** [pillpatrol.health](https://pillpatrol.health/)



**Devpost submission:** [devpost.com/software/drug-me-up](https://devpost.com/software/drug-me-up)



**Winner of the MLH Best Domain Name from GoDaddy Registry prize**



> ***Educational demo, not medical advice.*** Pill Patrol's interval estimates, interaction matching and AI-generated answers must not be used to start, change, delay or prescribe real doses. Always consult a pharmacist or doctor.



Developed for the **IKU Womxn In STEM Hackathon 2026**.

---

## Table of contents

* [Features](#features)
* [Tech stack](#tech-stack)
* [How it works](#how-it-works)
* [Project structure](#project-structure)
* [Data sources](#data-sources)
* [Managing the API key](#managing-the-api-key)
* [Known limitations and future work](#known-limitations-and-future-work)
* [Privacy and clinical safety](#privacy-and-clinical-safety)
* [Built with AI](#built-with-ai)
* [Team](#team)

---

## Features

* Medication log: record the medicines you take, with doses, and see at a glance when the next dose is coming up or due soon.
* Automated reminders: get prompted when a dose is due.
* Editable medical history: review and correct your medication history.
* Health visualisations and weekly reports: charts and a consolidated weekly report to track medication usage and wellbeing trends.
* Medication search: look up 17 curated sample medications plus 4,904 drug entries processed from openFDA label data (1,291 with interaction text), with brand-name recognition and synonym support.
* Dosing and lifestyle guidance: typical dosing interval and food/alcohol notes for the sample medications.
* Interaction awareness: known interaction pairs and interaction text matching to flag potential drug interactions.
* MedBot: a Gemini-powered conversational assistant with prompt-engineered safety guardrails. If AI is unavailable or disabled, MedBot falls back to rule-based responses from limited built-in notes and the rest of the app keeps working.
* Privacy by default: your log stays in your browser (`localStorage`). MedBot sends only your question and short chat history unless you opt in to sharing logged medicines.

## Tech stack

* Front end: HTML, CSS and JavaScript (single-page app in `public/index.html`)
* AI: Google Gemini API, called server-side
* Backend: Netlify serverless function (`netlify/functions/medbot.mjs`) with request-rate limiting
* Data: openFDA drug label data, processed into a searchable in-page database
* Hosting: Netlify with a custom HTTPS domain ([pillpatrol.health](https://pillpatrol.health/))

## How it works

Pill Patrol is a standalone front end (`public/index.html`) with the medication data embedded in the page, so it doesn't need a live connection to the FDA while running. MedBot requests go through a Netlify serverless function (`/api/medbot`) that calls Gemini server-side, so the API key never reaches the browser.

## Project structure

|Path|Description|
|-|-|
|`public/index.html`|Original standalone front end, including the embedded FDA medication database. Netlify publishes **only** `public/`.|
|`netlify/functions/medbot.mjs`|Server-side Gemini call. Never served as a public asset.|
|`netlify.toml`|Netlify publish directory and function configuration.|
|`.env.example`|Names of optional settings **only**. Never put your real API key here or in Git.|

## Data sources

* Sample dataset: 17 sample medications, each with a typical dosing interval, food and alcohol guidance, and known interaction pairs. Generated with AI assistance (see [Built with AI](#built-with-ai)).
* FDA data: files 1 and 2 (of 14) of the [openFDA drug label data](https://open.fda.gov/data/downloads/). From each label we kept only what the app uses: generic and brand names, active substances, dosage text and interaction text. This data is embedded in `public/index.html`.

> Files 3 to 14 are not included, so **some drugs are missing** from search.

## Managing the API key

**Limit impact:** Netlify rate-limits the function to 8 requests per 60 seconds per IP + domain, but this is not strong authentication and not a spending cap. Restrict the key to Gemini, set Google quotas and budget alerts (alerts are not hard limits), monitor usage, and consider CAPTCHA, user authentication or a server-wide quota before a high-traffic public launch.

## Known limitations and future work

* Incomplete drug coverage: because of storage space and time during the hackathon, only files 1 and 2 of the 14 openFDA label files were processed, so some medications are missing from search and interaction detection. Including the remaining files is planned for future updates.
* No accounts or cloud sync: data lives in your browser's `localStorage` only.
* Rate limiting is not a spending cap: see [Managing the API key](#managing-the-api-key) for steps to take before a high-traffic launch.

## Privacy and clinical safety

* Your medication log stays in your browser.
* By default MedBot sends Google only the question plus short chat history, not your medication log. If you opt in to MedBot privacy → Share logged medication names and doses, up to 25 names and doses are sent with each question. This option is off by default.
* Chat prompts can contain sensitive medical information. **Don't enter personally identifiable details.** Provide an appropriate notice, privacy policy and consent flow before any public launch, and review the [Gemini API data use terms](https://ai.google.dev/gemini-api/docs/api-key) for your billing tier.
* The API key stays out of users' browsers, HTML files and browser requests. It still lives in Netlify's secret store and Google's systems, so no setup can claim absolute security.
* Pill Patrol is an educational demo and is not a substitute for professional medical advice.

## Built with AI

Pill Patrol was built with the help of AI tools. Claude (Anthropic), ChatGPT (OpenAI) and Gemini (Google) were used to generate the code for `public/index.html` and to create the 17-medication sample dataset.

## Team

Developed for the **IKU Womxn In STEM Hackathon 2026** ([Devpost submission](https://devpost.com/software/drug-me-up)) by:

* Charlie McGown
* Isobel Clothier
* Laura Santos Casas
* Roberta De Filippis

