# DigiVisa

A frontend web application for digital visa processing and application management. DigiVisa provides a streamlined, user-friendly interface for submitting visa applications, uploading documents, and tracking application status in real time.

## Features

- **AI-Powered Validation** — Automated document scanning and verification workflow
- **Multi-Step Application Form** — Guided 3-step wizard for collecting personal info, uploading documents, and reviewing submissions
- **Real-Time Status Tracking** — Track application progress with a live activity log and timestamped processing events
- **Drag-and-Drop File Upload** — Upload passport scans and supporting documents (PDF, JPG, PNG)
- **Persistent Form State** — Application data is saved to `localStorage` so progress is not lost on page refresh
- **Responsive Design** — Works across desktop and mobile viewports

## Pages

| Page | File | Description |
|------|------|-------------|
| Landing | `index.html` | Hero section, features overview, testimonials, and FAQ |
| Apply | `apply.html` | Multi-step visa application form |
| Status | `status.html` | Application status tracker by Application ID |


## Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Custom properties, Flexbox, CSS Grid, animations
- **Vanilla JavaScript** — No frameworks or dependencies
- **Browser APIs** — `localStorage`, File API, Drag & Drop API

No build tools, package managers, or backend services are required.

## Project Structure

```
digivisa/
├── index.html      # Landing page
├── apply.html      # Visa application form (multi-step)
├── status.html     # Application status tracker
├── main.js         # FAQ accordion logic (home page)
├── apply.js        # Multi-step form navigation and validation
├── status.js       # Status simulation and activity log
├── script.js       # File upload and progress tracking
└── style.css       # Global styles and design tokens

## Application Flow

```
index.html  →  apply.html  →  status.html
(Landing)      (Apply)         (Track)
```

1. User lands on the home page and clicks **Apply Now**
2. Completes a 3-step form:
   - **Step 1** — Personal information (full name, passport number)
   - **Step 2** — Document upload (drag-and-drop or file picker)
   - **Step 3** — Review and submit
3. On submission, the user is directed to the status page
4. The status page simulates a processing pipeline with timestamped events

---

## Getting Started

No installation or build step is needed. Simply open `index.html` in a browser, or serve the folder with any static file server:

```bash
# Using Python
python -m http.server 8080

# Using Node.js (npx)
npx serve .
```

Then open `http://localhost:8080` in your browser.

---

## Deployment

DigiVisa is a fully static application. Deploy to any static hosting platform:

- **GitHub Pages** — Push to a `gh-pages` branch
- **Netlify** — Drag and drop the folder into the Netlify dashboard
- **Vercel** — `vercel deploy` from the project root
- **AWS S3** — Upload files to a public S3 bucket with static website hosting enabled

---
