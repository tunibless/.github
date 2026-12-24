# TuniBless — App Catalog & Use Cases

> Product brainstorm for the TuniBless e.V. tech ecosystem (draft, December 2026).
> Goal: turn free guidance that today runs mostly through chat groups into a structured, fair and scalable service.

## 🔎 Context (research summary)

| Insight | Source | What it means for us |
|---|---|---|
| ~29,000 young Tunisians follow TuniBless guidance, mostly through online chat groups | [African Manager](https://africanmanager.com/?p=571360), [Managers.tn](https://managers.tn/2026/04/20/30-000-dinars-pour-aller-en-allemagne-pourquoi-autant-de-jeunes-tunisiens-veulent-ils-partir/) | Chat groups do not scale → need triage, FAQ automation and personal case tracking |
| Some agencies charge up to 30,000 TND for services available far cheaper | same | Scam prevention must be a core product, not a side page |
| Official programmes already exist: THAMM Plus (B1 language prep + employer matching for Tunisia), AHK skilled-labour initiative, Make it in Germany job listings | [Make it in Germany](https://www.make-it-in-germany.com/en/looking-for-foreign-professionals/support/projects), [AHK](https://www.ahk.de/en/services/skilled-labour-for-germany) | Don't compete — **link and prepare candidates** for these programmes |
| Recognition is guided by the official Anerkennung portal + chatbot "Aidy"; AI translation is still weak for Arabic | [Anerkennung in Deutschland](https://www.anerkennung-in-deutschland.de/html/en/pro/optimised-recognition-knowledge-management.php) | Our edge: **Tunisian Arabic + French** guidance on top of official sources |
| Advice centres use web apps for case management (e.g. IQ NRW web app) | [Netzwerk IQ](https://www.netzwerk-iq.de/en/offers/iq-good-practice/counselling-and-job-training-of-migrants/iq-nrw-web-app) | Proven model for our Guidance app |
| Integreat: free, multilingual, self-hostable local information platform | [Integreat](https://integreat-app.de/en) | Reuse/inspire for "first steps in Germany" content |

---

## 1. 🪪 Member Space & Digital Identity — `tunibless-platform`
**Users:** young candidates, volunteers, admins
**Use cases**
- Single account (FR/EN/AR-RTL/DE), profile, goal (study / Ausbildung / work / volunteering)
- Document vault: diplomas, transcripts, translations, language certificates, passport copy (encrypted)
- Portfolio & CV generator (German Lebenslauf format)
- Progress dashboard: "where am I in my path?"

## 2. 🧭 Guidance & Case Management — `tunibless-guidance`
**Users:** candidates, volunteer advisers, chapter coordinators
**Use cases**
- Intake questionnaire → automatic triage by path and readiness (language level, diploma, budget)
- One case file per person, assigned adviser, notes, next actions, reminders
- Standard checklists per path (Ausbildung, study, skilled work, recognition, visa)
- Appointment booking (online / in chapter), group info sessions

## 3. 📊 Admin & Impact Dashboard — `tunibless-admin`
**Users:** board, coordinators, funders
**Use cases**
- Members, volunteers, chapters, activities in one place
- Impact KPIs: registrations, cases closed, arrivals in Germany, by city / path / gender
- Exports for annual reports, grant applications and partners

## 4. 🎓 TuniBless Academy — `tunibless-academy`
**Users:** candidates, volunteer teachers
**Use cases**
- German A1→B2 learning paths, "Ausbildung explained", life & work culture in Germany
- Video lessons, quizzes, certificates of completion
- Live classes (scheduled), replay library

## 5. 🗣️ German Trainer — `tunibless-german-trainer`
**Use cases**
- Goethe / telc / ÖSD-style practice tests, vocabulary flashcards (spaced repetition)
- AI speaking & interview practice (job interview simulator in German)

## 6. 🤝 Mentor & Alumni Network — `tunibless-mentors`
**Users:** Tunisians already in Germany, newcomers
**Use cases**
- Mentor matching by city, profession, employer type
- "Buddy on arrival": first weeks support (Anmeldung, bank, insurance)
- Success stories (with consent) to inspire and build trust

## 7. 💬 Community & Q&A — `tunibless-community`
**Use cases**
- Moderated forum replacing noisy chat groups; best answers become FAQ
- Topic channels: Ausbildung, study, nursing, IT, visa, recognition

## 8. 📍 Chapters Portal — `tunibless-chapters`
**Users:** local chapters (Tunis, Gabès, Sfax, Gafsa…)
**Use cases**
- Each chapter manages its page, team, activities and volunteers
- Shared calendar and reporting to the board

## 9. 🎟️ Events — `tunibless-events`
**Use cases**
- Orientation forums, workshops, webinars: registration, QR check-in, attendance stats, feedback forms

## 10. 💼 Opportunities Board — `tunibless-opportunities`
**Use cases**
- Curated, verified Ausbildung places and jobs (incl. links to official programmes such as THAMM Plus, AHK, Make it in Germany)
- Profile-based matching and alerts
- "Employer pays" fair-recruitment label

## 11. 🏢 Employer Portal — `tunibless-employers`
**Users:** German companies, chambers
**Use cases**
- Post Ausbildung places, browse pre-screened anonymised profiles, schedule video interviews
- Onboarding & integration checklist for the company

## 12. 🎓 Study & Scholarship Finder — `tunibless-study-finder`
**Use cases**
- Tuition-free universities, admission requirements, deadlines, DAAD and other scholarships
- Deadline reminders linked to the member's profile

## 13. 🛡️ Scam Alert — `tunibless-scam-alert`
**Use cases**
- "Check before you pay": verify an agency, contract or offer against known red flags
- Anonymous scam reports, public warning list (moderated, legally reviewed)
- Education: what is free, what costs money, official fees

## 14. 📚 Official Guides — `tunibless-guides`
**Use cases**
- Step-by-step guides FR/AR/DE: recognition (Anerkennung), visa types, blocked account, health insurance, Anmeldung
- Always linking to official sources; versioned and dated content

## 15. 🤖 AI Assistant (web + WhatsApp) — `tunibless-assistant`
**Use cases**
- Answers FAQs in Tunisian Arabic, French, German and English, 24/7
- Grounded only on TuniBless guides + official sources; hands over to a human adviser
- Collects intake answers and opens a case automatically

## 16. 📄 Document Check (OCR) — `tunibless-doc-check`
**Use cases**
- OCR of diplomas, transcripts, certificates → structured data for the case file
- Completeness check before submission (missing translation, expired passport, wrong format)

## 17. 📥 Inbox AI — `tunibless-inbox-ai`
**Use cases**
- Classifies incoming emails/messages (study, Ausbildung, job, complaint, scam report, partner)
- Routes to the right chapter or adviser, drafts replies for review

## 18. ⚙️ Automations — `tunibless-automations`
**Use cases**
- n8n workflows: welcome sequences, reminders, adviser assignment, weekly reports, newsletter

## 19. 💳 Membership & Donations — `tunibless-donations`
**Use cases**
- Membership fees and donations: Konnect / Flouci (Tunisia), SEPA / PayPal (Germany)
- Donation receipts (Spendenquittung), donor CRM

## 20. 🙋 Volunteer Management — `tunibless-volunteers`
**Use cases**
- Volunteer onboarding, skills, availability, task assignment, hours and recognition certificates

## 21. 🌐 Website & Blog — `tunibless-website`
**Use cases**
- Multilingual public site, news, events, guides, SEO; replaces the old Wix page

## 22. 📱 Mobile App — `tunibless-mobile`
**Use cases**
- Member space, notifications, events, assistant and courses on mobile (offline-friendly)

---

## 🧱 Shared foundations
| Repo | Purpose |
|---|---|
| `tunibless-ui` | Design system (Tailwind, RTL, FR/EN/AR/DE) |
| `tunibless-auth` | Single sign-on for all apps, roles & permissions |
| `tunibless-infra` | Docker, CI/CD, hosting, backups |
| `.github` | Org profile, templates, policies |

## 🔐 Principles
- **Privacy by design (GDPR):** minimal data, encryption of documents, consent, data export & deletion
- **Official sources first:** guidance always links to government / chamber sources
- **Free for candidates:** no hidden fees; fair-recruitment (employer pays)
- **Accessible & multilingual:** mobile-first, low bandwidth, Arabic RTL

## 🚀 Roadmap proposal
| Phase | Apps |
|---|---|
| **1 — Foundation** | Platform (1), Guidance (2), Guides (14), AI Assistant (15), Website (21) |
| **2 — Learning & community** | Academy (4), Mentors (6), Chapters (8), Events (9), Admin (3) |
| **3 — Opportunities & scale** | Opportunities (10), Employers (11), Scam Alert (13), Doc Check (16), Donations (19), Mobile (22) |
