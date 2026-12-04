# StudyNova

### Save it while you browse. Study what matters when it counts.

Your slides say one thing. Your model paper tests another. That useful YouTube video is buried somewhere in your notes.

**StudyNova brings them into one course workspace—and turns them into a source-backed path from “I got this wrong” to “here’s what to review.”**

[Open the team demo](https://studynova.ink) · [Watch the draft demo](artifacts/StudyNova-demo-90s.mp4) · [See the workflow](#how-the-study-loop-works) · [Danush’s contributions](#danushs-contributions--backend-data-and-deployment) · [Run locally](#run-locally)

> **Team demo:** The hosted workspace requires the shared team login. Screenshots and the draft recording use fixture data; the recording shows an earlier UI and simulated AI.

![Animated StudyNova workflow: capture a page or video, organize it in a module, practice with cited questions, and trace a likely learning gap](docs/visuals/study-loop.gif)

[Prefer a still image? View the non-animated workflow.](docs/visuals/study-loop-static.png)

## The problem: the useful stuff gets scattered

A student preparing for an exam may have lecture slides, PDFs, notes, past papers, websites and YouTube videos spread across several places. It is easy to save a link for later; it is much harder to remember **where it belongs, what it supports, and which part is worth revisiting before the exam**.

| The moment | What gets in the way |
| --- | --- |
| **“This video explains it!”** | The link gets copied somewhere else—and may never be opened again. |
| **“Quiz me for this exam.”** | The student must gather and organize class material and decide which sources to use. |
| **“I got it wrong.”** | A correct answer alone may not reveal the earlier concept the student needs to review. |

## How the study loop works

| | In StudyNova | Why it matters |
| --- | --- | --- |
| **1 · Capture** | Save an open webpage or YouTube tab from the Chrome extension into a chosen course, exam and module. | Collect useful material while it is still in front of you. [How capture works](#how-browser-capture-works). |
| **2 · Connect** | Build a concept web from the selected module's materials; inspect the cited source for a concept or connection. | Move from a pile of resources to a map of related ideas. |
| **3 · Practice** | Generate cited questions from module material and reuse eligible stored questions. | Return to practice without rewriting the same instructions for each question. |
| **4 · Trace & revise** | Follow prerequisite links after a missed answer; use tagged past and model papers to help weight revision priorities. | See a possible gap and choose a more focused next step. |

> **The distinctive idea is the connected workflow:** browser capture → course organization → cited practice → prerequisite tracing. Each step keeps the student's own materials close to the learning decision.

<details>
<summary><strong>Try the story: what happens after a wrong answer?</strong></summary>

Imagine a student misses a question about **backpropagation**. StudyNova follows the prerequisite edges in the concept web and may identify the **chain rule** as a possible or likely gap. The learner can open the supporting slide citation and use the revision path to review before trying again. The label is a heuristic, not a diagnosis.

</details>

<details>
<summary><strong>What do model papers actually change?</strong></summary>

When a resource is tagged as a past or model paper, the build process identifies concepts that appear in those papers. The revision planner can give more weight to concepts that appear across papers. Questions still use the selected module's available pages; tagging a paper does **not** currently guarantee that every question is taken only from that paper.

</details>

<details>
<summary><strong>Does this mean zero hallucinations or AI cost?</strong></summary>

No. StudyNova checks whether supporting quotes occur on the cited pages and can refuse an answer without usable material, but quote verification does not guarantee that an interpretation is correct. Stored questions and cached AI results can avoid some repeated requests; builds and new questions still use AI calls. Time, token and cost savings have not been measured.

</details>

### How is this different from an AI notebook?

Tools such as [Google's notebook experience](https://support.google.com/gemininotebook/answer/16215270?co=GENIE.Platform%3DDESKTOP&hl=en) can also import web and YouTube sources, and [generate quizzes](https://support.google.com/gemininotebook/answer/16958963?hl=en). StudyNova's focus is the **combination** of an extension-based capture flow, course/exam/module organization, paper-informed revision weights, and a deterministic walk through prerequisite concepts after a missed answer. This is a description of StudyNova's design, not a claim that another product lacks every individual feature.

Built by Danush, Priyanka and Rohith at HackUMass XIV. Priyanka led the AI service, Danush led the API, data and deployment work, and Rohith led the web app and Chrome extension; integration and testing were collaborative. Read the [HackUMass project write-up](https://dev.to/priyankapurushothamumass/studynova-a-study-tool-that-shows-its-sources-built-at-hackumass-xiv-6b).

![StudyNova concept web and source materials](docs/screenshots/02-concept-web.jpg)

## What students can do

- **Organize:** group material by course, exam and module. The workspace provides course and module overviews.
- **Collect:** upload PDF or PPTX files, add links, or save an open webpage or YouTube video using the Chrome extension.
- **Build a concept web:** extract concepts with evidence, create embeddings, find candidate relationships and display verified connections. Builds run as background jobs, so the UI can show status while the learner continues using the site.
- **Practice with sources:** request questions, answer them, see feedback and open the cited material. The adaptive selector prioritizes weaker concepts and recent misses.
- **Find a likely gap:** trace a missed concept backward through prerequisite edges and show a possible or likely underlying gap with evidence.
- **Revise:** view a time-budgeted revision plan or review path, and use a Boss Battle as a practice session.
- **Work with lectures:** upload audio, view captions and flagged terms, and save corrections. Availability and quality of real transcription depend on the configured AI service and source.
- **Use accessibility controls:** adjust reading and contrast settings, reduce motion, navigate the outline with a keyboard, and use read-aloud where the browser supports it.

These are implemented features, not a claim that every model output is correct. Evidence, generated content and model behavior should be reviewed against the original source.

## Demo walkthrough

[Watch the 90-second draft demo (MP4)](artifacts/StudyNova-demo-90s.mp4) · [WebM](artifacts/StudyNova-demo-90s.webm) · [Narration](artifacts/StudyNova-demo-narration.txt)

The draft recording uses fixture data and simulated AI, and shows an earlier UI. It does not demonstrate real Gemini output or verified YouTube transcription.

1. Open [studynova.ink](https://studynova.ink), sign in with the team credentials and select a course, exam and module. For a new demonstration, create a clearly named isolated module.
2. Add a text-based PDF or PPTX, or capture a webpage from Chrome. Wait for material processing to finish.
3. Select **Build concept web**. The job indicator remains visible while processing; the progress bar is indeterminate because the backend does not report a percentage. Large decks can take several minutes and consume multiple AI requests.
4. Explore the **Concept web**, **Material map** and **Outline**. Open a concept or connection to inspect its evidence.
5. Start a **Practice quiz**, submit an answer and, when offered, select **Show learning gap**. Follow the trace and open its citation.
6. Explore the **Revision plan**, **Boss battle**, or **Lecture captions**. Use isolated demo material and verify the AI mode before describing generated content as real model output.

### Browser capture extension

1. In Chrome, open `chrome://extensions`, enable **Developer mode**, select **Load unpacked**, and choose this repository's `extension/` directory. Pin **StudyNova Capture** to the toolbar.
2. Sign in to StudyNova in a Chrome tab and leave that tab open. The extension uses that existing website session; it does not ask for or store the shared password.
3. Open a webpage or YouTube video, click the toolbar icon, choose the course, exam and module, and select **Save current tab**. Refresh the module to see the resource and its processing status.

The extension is unpacked, not a published Chrome Web Store release. It captures content only after the user chooses to save it; browser-protected pages cannot be captured. See [extension/README.md](extension/README.md).

### How browser capture works

The extension uses Chrome's `activeTab` and scripting permissions to read the selected tab's URL, title and a limited amount of visible page text when the student chooses to save it. Its popup loads the course hierarchy so the student can choose where the resource belongs. The extension then locates an open StudyNova tab and performs the allowed API requests from that tab's origin, using its existing session cookie; it does not ask for or store the team password.

Module B receives the resource, validates and sanitizes the captured input, and starts processing it for the selected module. The student can refresh StudyNova to see the resource and its processing state. For implementation details, see the [extension worker](extension/worker.js), [capture helpers](extension/capture.js), and [resource service](api/src/services/resources.ts).

## Screenshots

The repository's screenshots use deterministic demo material. They illustrate the workflow; some visual details and production configuration have changed since they were captured.

| Concept web | Evidence and citations |
| --- | --- |
| ![Concept web](docs/screenshots/02-concept-web.jpg) | ![Cited connections](docs/screenshots/03-every-link-cited.jpg) |

| Practice and feedback | Root-cause trace |
| --- | --- |
| ![Practice with citations](docs/screenshots/05-practice-with-citations.jpg) | ![Likely learning gap](docs/screenshots/06-likely-gap.jpg) |

| Material map | Revision plan |
| --- | --- |
| ![Material map](docs/screenshots/04-material-map.jpg) | ![Revision plan](docs/screenshots/08-revision-plan.jpg) |

More: [landing page](docs/screenshots/01-landing-page.jpg) · [source refusal](docs/screenshots/09-not-in-your-materials.jpg) · [lecture captions](docs/screenshots/10-lecture-captions.jpg) · [Boss Battle](docs/screenshots/11-boss-battle.jpg) · [accessibility settings](docs/screenshots/12-accessibility-settings.jpg).

## Architecture

```mermaid
flowchart LR
  Browser["Browser: React UI + Chrome extension"] -->|"HTTPS, same-origin /api"| Caddy["Host Caddy: TLS + forward_auth"]
  Caddy -->|"session check, loopback"| Auth["Session gateway"]
  Caddy -->|"loopback"| UI["UI container: Caddy + static assets"]
  UI -->|"/api, Docker network"| API["Module B: Express / TypeScript"]
  API -->|"private HTTP"| AI["Module A: FastAPI / Python"]
  API -->|"TLS"| Atlas[("MongoDB Atlas + GridFS")]
  AI -->|"server-side API key"| Gemini["Google Gemini API"]
```

| Component | Responsibility |
| --- | --- |
| `web/` | React, TypeScript, Vite and React Flow workspace. Production assets are built with Node 22 in Docker. |
| `extension/` | Chrome toolbar capture using an already signed-in StudyNova tab and the same-origin backend. |
| `auth-service/` | Shared-credential login, server-side sessions, login rate limits and origin checks. |
| `api/` | Node.js/Express API, persistence, validation, jobs, caching, graph building, readiness, trace and revision logic. |
| `ai-service/` | FastAPI service for parsing and model operations. Only this service calls Gemini. `FakeGemini` supplies deterministic responses for offline testing. |
| `contracts/`, `fixtures/` | Shared API shapes, schema validation and deterministic data. Existing `studyweave` identifiers are retained where changing them could break compatibility. |
| `deploy/` | Dockerfiles, Compose files, Caddy examples, vector-index definition and operational scripts. |

## Run locally

### Prerequisites

- Docker Engine and Docker Compose.
- Node.js 20.19+ for the API; Node.js 22 for the web app and its tests.
- Python 3.11 for standalone AI and authentication tests.
- Chrome for the unpacked extension; Playwright Chromium for browser tests.

No Atlas or Gemini credentials are needed for the isolated fake-AI stack below. Run these commands from the repository root:

```sh
# Start isolated local MongoDB, fake Module A, and Module B.
docker compose -p studynova-local -f deploy/docker-compose.test.yml up --build -d

# Seed only that isolated local database; never use this command on production data.
curl -X POST http://127.0.0.1:3000/api/dev/seed

# Start the frontend in another terminal.
npm --prefix web ci
npm --prefix web run dev
```

Open the Vite URL printed in the terminal. Vite forwards `/api` to the local backend. For a **frontend-only fixture demo**, run `VITE_MOCK=1 npm --prefix web run dev` instead. Fake AI responses are deterministic fixtures; they do not demonstrate real AI quality on arbitrary learning material.

For local Chrome capture, set the extension's **API connection** to `http://127.0.0.1:3000` and keep an API-origin browser tab open. Do not expose the local endpoint publicly. Further details: [web](web/README.md), [backend](api/README.md), [AI service](ai-service/README.md), and [extension](extension/README.md).

## Testing

From the repository root:

```sh
# Backend: temporary mongodb-memory-server; first run may download MongoDB.
npm --prefix api ci
npm --prefix api run build
npm --prefix api test

# Frontend and browser tests.
npm --prefix web ci
npm --prefix web test
npm --prefix web run test:components
VITE_MOCK=1 npm --prefix web run build
(cd web && npx playwright install chromium && npm run test:browser)

# Offline AI tests: use an isolated Python 3.11 environment.
python3.11 -m venv .venv
.venv/bin/pip install -r ai-service/requirements.txt
env -u GEMINI_API_KEY -u RUN_LIVE_GEMINI_TESTS FAKE_GEMINI=1 .venv/bin/python -m pytest -q ai-service

# Session gateway tests.
.venv/bin/pip install -r auth-service/requirements.txt pytest httpx
.venv/bin/python -m pytest -q auth-service
```

The AI test suite blocks external networking for offline tests; real Gemini tests require explicit opt-in and an approved key/quota. API-to-A HTTP integration tests require a running fake Module A and `AI_INTEGRATION_URL`; without it, those tests are skipped. GitHub Actions runs the frontend, backend, AI, authentication and contract checks. See [CI workflow](.github/workflows/ci.yml) and the [specification audit](docs/SPECIFICATION_AUDIT.md) for coverage and remaining gaps; older audit statements are historical and should not be treated as a live deployment status.

## Current limitations

- One shared team login; backend progress is not isolated by individual learner. Browser XP is per module and local to that browser.
- Model responses can be slow, rate-limited or unavailable. Large builds may take several minutes; the UI progress bar is indeterminate and does not survive a page reload.
- Fake mode is useful for deterministic tests but does not generate personalized content from arbitrary materials.
- Real video transcription, audio quality and all possible document formats are not established by the synthetic smoke test. Static web extraction and scanned documents have limitations.
- Multiplayer QR-code battle remains blocked pending a team product/API decision.
- The extension must currently be loaded unpacked in Chrome. The hosted application is team-authenticated, not a public multi-user service.

## Danush’s contributions — backend, data and deployment

Danush was responsible for Module B and the integration and infrastructure work that connects StudyNova's interfaces, services and data. The application is a team project: the AI service, frontend and extension were built by Priyanka and Rohith, and the final end-to-end work involved collaboration across modules.

### API and backend integration

- Built the Node.js, TypeScript and Express API used by the web app and Chrome extension. Module B validates requests, exposes study and resource routes, and communicates with Module A over its internal HTTP interface.
- Integrated the shared API contracts and deterministic fixtures; added backend unit, contract and integration tests using Vitest, Supertest, AJV and an isolated MongoDB instance.
- Implemented MongoDB persistence for the course hierarchy, resources, concepts, edges, questions, attempts, jobs, lecture corrections and cached AI responses; original uploads are retained in GridFS.
- Implemented resource validation, deduplication, text sanitization and asynchronous processing, including PDF/PPTX signature checks and upload-size limits.
- Built the concept-web orchestration: bounded extraction and relationship batches, embeddings, evidence checks, background jobs, error handling and cached AI requests.
- Implemented readiness scoring, prerequisite root-cause tracing, adaptive question selection and revision planning; connected lecture-correction persistence to the API.
- Integrated and tested real Gemini through Module A, maintained fixture-backed fake mode for offline tests, and investigated production issues such as long builds and concept-ID collisions.
- Worked on the Vultr deployment, Docker/Compose configuration, Caddy HTTPS and session integration, Atlas connectivity, firewall boundaries, monitoring and rollback procedures. Also contributed follow-up UI fixes and end-to-end integration testing.

The following sections explain those backend and deployment components in more detail.

### From source to concept web

1. Module B validates an upload or captured resource, stores its metadata and original uploaded file in MongoDB/GridFS, and schedules extraction. Document uploads have a 20,000,000-byte limit and PDF/PPTX signature checks.
2. Extracted or captured text is treated as untrusted: controls and zero-width/format characters are stripped and stored page text is capped. Module A returns page-level material to the backend.
3. A build job requests concepts in bounded batches. Module A verifies that evidence quotes occur on the cited pages; Module B checks evidence again before storing a concept. A build with no verifiable concepts reports an error.
4. Concepts receive 768-dimensional embeddings. The backend chooses candidate pairs, then asks Module A to type relationships. Edges must have valid endpoints and verified evidence on both sides. Large or overloaded relationship batches can be split and retried.
5. Valid concepts, edges, questions, attempts, jobs and corrections persist in MongoDB. AI results use a time-limited cache. The UI polls job state and loads the resulting graph.

A verified citation means the quoted text was found in the referenced material. It is not a guarantee that the model's interpretation or a student's understanding is correct.

### Readiness, tracing and XP

Readiness uses recent correct and incorrect attempts with a recency-weighted calculation. When a question is missed, the tracer walks incoming `prerequisite` edges, ranks weaker reachable concepts, and returns a path and source evidence. Its **possible/likely** label is a heuristic, not a diagnosis. Question selection filters for verified, cited questions and prioritizes lower-readiness concepts.

The current application uses one shared team login: it does not distinguish individual learners' backend attempts. Displayed **Earned XP** is separated by module but stored in the current browser; it does not sync across devices. The earlier combined browser XP is not automatically attributed to modules.

### Vultr deployment

StudyNova has one team environment at [studynova.ink](https://studynova.ink), hosted on an existing Ubuntu 24.04 Vultr server with Docker Compose and MongoDB Atlas. The diagram above shows the intended request flow. The following is a **snapshot of the configuration inspected on December 3, 2026**, not a promise that infrastructure or model settings will never change:

| Service / setting | Observed configuration |
| --- | --- |
| Host | Vultr Ubuntu server at `155.138.234.110`; host Caddy handles HTTPS on ports 80/443. |
| Web UI | Docker container bound to `127.0.0.1:3007`; Node 22 builds the static frontend inside Docker. |
| Module B API | Docker container bound to `127.0.0.1:3003`; its internal service port is 3000. |
| Session gateway | Bound to `127.0.0.1:3009`; host Caddy checks sessions before forwarding protected requests. |
| Module A | Internal Docker-network service on port 8001; no host-published port. |
| Gemini | `FAKE_GEMINI=0`, primary `gemini-3.5-flash`, fallback `gemini-flash-lite-latest`, embedding model `gemini-embedding-001`. Model availability and quota depend on the key's project. |
| Neighbor lookup | `VECTOR_MODE=cosine`: backend cosine fallback is currently selected, even though an Atlas Vector Search index is supported and was previously tested. |

#### Network, DNS and SSH

- Point the already-owned domain to the approved server. Caddy obtains and serves HTTPS certificates; retain its certificate data during upgrades.
- The Vultr firewall is intended to allow public TCP **80/443** and restrict **SSH 22** to approved administrator IPs. Keep application, AI, MongoDB and session-gateway ports off the public internet. Firewall rules and IP addresses can change: verify them in the Vultr control panel before troubleshooting.
- Use an individual SSH key and a restricted source IP. For the existing setup, an administrator can connect with `ssh -i ~/.ssh/studynova_vultr root@155.138.234.110`; the private key stays on that administrator's computer. Prefer a dedicated least-privilege deployment account as the workflow matures.
- Allow the server's public IP in the Atlas network access list, and use a database user with only the permissions needed by the application. Keep Atlas credentials and Gemini keys in protected server-side environment configuration; never expose them in the frontend, extension or Git.
- Install Docker Engine and the Compose plugin using the [official Ubuntu Docker instructions](https://docs.docker.com/engine/install/ubuntu/) and [Compose plugin guide](https://docs.docker.com/compose/install/linux/). Do not create another server, change billing or open firewall/database access without the owner's approval.

#### Login and service boundaries

The website uses a branded login backed by a server-managed session. The gateway reads the existing credential hash from a read-only mount; passwords are not stored in the extension or browser localStorage. Cookies are `HttpOnly`, `Secure` and `SameSite=Strict`; unsafe requests are subject to origin checks. Host Caddy uses `forward_auth`, and the API subdomain is configured to return 404 rather than expose an alternate application API.

Sessions and login-attempt limits are held in one gateway process; restarting it signs users out and resets its in-memory limiter. Shared credentials mean no individual identity or per-user access control. See [session architecture](deploy/SESSION_AUTH.md), noting that parts of that document describe the earlier migration rather than the present deployment.

#### MongoDB Atlas and vector search

MongoDB Atlas persists courses, resources, concepts, edges, questions, attempts, job state, lecture corrections and cached AI responses. GridFS stores original uploaded file bytes. The backend creates ordinary indexes at startup; it must not automatically seed or reset the production database.

The optional Atlas Vector Search index is defined in [deploy/atlas-vector-index.json](deploy/atlas-vector-index.json):

- Index: `concept_embedding` on the `concepts` collection.
- Vector path: `embedding`, **768 dimensions**, cosine similarity.
- Filter path: `moduleId`, used to scope candidate retrieval.

When enabled, the Atlas neighbor finder uses `$vectorSearch`; the code falls back to an in-process cosine finder if the index/query is unavailable. **The currently observed production setting is `VECTOR_MODE=cosine`**, so do not describe current requests as using Atlas Vector Search. Check Atlas index readiness, permissions, deployment eligibility and the configured mode before changing it; see [MongoDB's Vector Search documentation](https://www.mongodb.com/docs/vector-search/).

#### Configuration, rollout and rollback

**Credentials and server access are required for production operations.** Never commit `.env` files, credentials, hashes, session cookies, private keys or generated secrets. Do not print `docker compose config` with populated environment values into shared logs. The repository includes [example environment settings](deploy/.env.example); the live host also uses deployment-specific private environment files and Compose overrides, which must be inspected before any rollout.

Before changing a live service:

1. Identify the exact reviewed source revision, running images, Compose files, overrides, environment files and volume mappings. Back them up in a root-restricted, timestamped location. Preserve the current Caddyfile and certificates.
2. Build the replacement image, validate the full candidate Compose/Caddy configuration without exposing secrets, and recreate only the services being updated. Preserve the session gateway, backend origin checks, loopback bindings, Atlas data and volumes.
3. Check HTTPS and login, deny unauthenticated API requests, verify the API subdomain cannot bypass the gate, check container health and Atlas readiness, then exercise a small isolated demo workflow.
4. On a critical failure, restore the backed-up configuration and recorded images, validate before reloading Caddy, and verify authentication and health again. Do not delete volumes or run destructive database commands as part of rollback.

Useful read-only checks on the server include:

```sh
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
sudo systemctl is-active caddy
docker exec deploy-api-1 node -e "fetch('http://127.0.0.1:3000/readyz').then(r => console.log('Atlas readiness:', r.status))"
```

Container names can differ in a future deployment. The historical [cloud setup](deploy/CLOUD_SETUP.md), [deployment README](deploy/README.md), and [team deployment notes](deploy/TEAM_WORKING_APP.md) contain useful background but include earlier fake-mode/Basic-auth instructions. Do not run their seed, Caddy or Compose commands against the current host without reconciling them with the live configuration. The older smoke script's Basic-auth option is not a substitute for testing the current session login.

#### Gemini and data handling

`FAKE_GEMINI=1` selects fixture responses; `FAKE_GEMINI=0` uses a server-side key and real model calls. Production was observed in real mode on December 3, 2026. A synthetic live test previously produced cited concepts, relationships and a quiz question; real YouTube transcription quality and all model behaviors were not independently verified.

A concept build may make multiple extraction, embedding and relationship calls, including retries. Check the project's model access, rate limits and billing before changing the key or model. The project was reported as free tier; Google's [Gemini pricing and data-use details](https://ai.google.dev/gemini-api/docs/pricing) explain the current terms, including possible use of free-tier content to improve products. Use non-sensitive sample material for smoke tests and do not change billing without authorization.
