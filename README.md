# Project Udyam Digital

A small business owner talks to an AI advisor on their phone, in English or Hindi, gets one clear monthly price, completes KYC by photo and tracks the order, without a sales visit.

### DEMO 
https://drive.google.com/file/d/15cCyJXTFYchomhYF5hWKr0gtiwDLr6y1/view?usp=drivesdk


## What it does

| Module | What the owner or staff member gets | Route |
|---|---|---|
| **Advisor** | A chat that asks about the business and recommends a bundle from the catalogue, with a plain reason for each product | `/advisor` |
| **Quote and checkout** | One monthly price, add-ons to toggle, and products they can't buy listed with the reason | `/quote` |
| **Smart KYC** | Per-purpose consent, four document photos, 17 checks, and a specific fix hint for anything wrong | `/kyc/:orderId` |
| **Tracker** | Timeline, a date for each service and self-service install slots, instead of calling support | `/track`, `/track/:orderId` |
| **Back-office** | Leads the journey didn't close, with a score, reasons, a suggested channel, assignment and business insights | `/backoffice` |

**The AI never decides a product or a price.** Gemini gathers the facts and explains the result. A deterministic rules engine picks products, eligibility, quantities and prices. A guard checks every rupee amount and product in each reply against the engine's results, retries once if one doesn't match, then falls back to a template.

## Architecture

![System architecture](docs/images/system-architecture.webp)

<img width="1920" height="1080" alt="Screenshot (593)" src="https://github.com/user-attachments/assets/6416b62e-f84f-4cad-b811-15cddea51c9e" />
<img width="1920" height="1080" alt="Screenshot (594)" src="https://github.com/user-attachments/assets/1851df35-49d7-4cad-9a81-3fbe1fc0e4f0" />
<img width="1920" height="1080" alt="Screenshot (595)" src="https://github.com/user-attachments/assets/4c0bb58d-091b-4ee5-a78a-732082c44cce" />
<img width="1920" height="1080" alt="Screenshot (596)" src="https://github.com/user-attachments/assets/e1fd8c59-8339-4e13-8155-cb7d726f43b7" />
<img width="1920" height="1080" alt="Screenshot (597)" src="https://github.com/user-attachments/assets/4d71033a-e7d4-4fec-9079-e3c6e944e9a1" />
<img width="1920" height="1080" alt="Screenshot (598)" src="https://github.com/user-attachments/assets/d888f086-bde7-4bd0-9340-b8a1bd5b0027" />
<img width="1920" height="1080" alt="Screenshot (599)" src="https://github.com/user-attachments/assets/b3d5a362-4c6c-4245-b353-627597edb0d2" />
<img width="1920" height="1080" alt="Screenshot (600)" src="https://github.com/user-attachments/assets/e86310d5-5b50-4400-a31c-4122f779c04b" />
<img width="1920" height="1080" alt="Screenshot (601)" src="https://github.com/user-attachments/assets/ac1f4a8a-950c-40e1-aa45-0d5be372b138" />
<img width="1920" height="1080" alt="Screenshot (602)" src="https://github.com/user-attachments/assets/09d62494-4b68-4c79-b46e-b139427469d4" />
<img width="1920" height="1080" alt="Screenshot (603)" src="https://github.com/user-attachments/assets/4a8fc42c-8eae-4576-b353-c6e3b2f55ac0" />
<img width="1920" height="1080" alt="Screenshot (605)" src="https://github.com/user-attachments/assets/b383f8a8-988c-4105-8783-4e4fcb1112bf" />
<img width="1920" height="1080" alt="Screenshot (609)" src="https://github.com/user-attachments/assets/3cb25d57-01b1-4473-890f-d911d68ebf38" />
<img width="1920" height="1080" alt="Screenshot (610)" src="https://github.com/user-attachments/assets/7f91ab7e-3003-4d92-b341-55c73f470a4a" />
<img width="1920" height="1080" alt="Screenshot (611)" src="https://github.com/user-attachments/assets/dc0f32e9-0f46-470b-859b-0d63f09dee3f" />
<img width="1920" height="1080" alt="Screenshot (612)" src="https://github.com/user-attachments/assets/e770f5b1-1623-4c96-a76f-56fc5177a9cf" />
<img width="1920" height="1080" alt="Screenshot (614)" src="https://github.com/user-attachments/assets/a11f8aba-2c1e-4383-9c3b-eb725141a3a3" />

<img width="1920" height="1080" alt="Screenshot (615)" src="https://github.com/user-attachments/assets/ca7a7d91-cf8b-403d-9e5c-4b5f824de25e" />
<img width="1920" height="1080" alt="Screenshot (617)" src="https://github.com/user-attachments/assets/6388e115-d00b-4df8-bb83-3608f97b8031" />



## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript, Vite 8, Tailwind CSS 4, react-i18next |
| Backend | Spring Boot 3.5, Java 21, Maven, Flyway |
| AI service | Python 3.12, FastAPI, google-genai, OpenCV |
| AI models | `gemini-3-flash-preview` (advisor), `gemini-3.1-flash-lite` (document reading) |
| Database | Neon serverless PostgreSQL (no Docker or local Postgres) |
| Propensity model | scikit-learn logistic regression, trained offline |

## Repository layout

```text
backend/      Spring Boot: rules engine, orders, KYC, tracker, back-office, mock registries
ai-service/   FastAPI: advisor, guard, document extraction; ml/ holds the training script and report
frontend/     React app: customer journey and /backoffice
data/         Provided CSVs and 47 specimen KYC images (synthetic)
docs/         Case study, HANDOFF.md (detailed build notes), architecture images
```

## Run it locally

### Prerequisites

- Java 21 and Maven 3.9+
- Python 3.12
- Node 24 and npm
- A [Neon](https://neon.tech) project. Use the **direct** connection host, without `-pooler`
- A [Google AI Studio](https://aistudio.google.com) API key
- Outbound TCP 5432 open. Some Wi-Fi networks block it; if the backend times out connecting, try a hotspot

### 1. Configure the backend

Copy `backend/src/main/resources/application-local.yml.example` to `application-local.yml` in the same folder. It's git-ignored. Fill it in like this:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://<your-neon-host>/neondb?sslmode=require&reWriteBatchedInserts=true
    username: <your-neon-username>
    password: <your-neon-password>

app:
  ai-service:
    token: <shared-secret, same value as INTERNAL_TOKEN below>
  backoffice:
    key: <choose-a-passcode>      # without this, /backoffice stays locked
  demo-mode: true                 # optional: tracker demo controls
```

### 2. Configure the AI service

Copy `ai-service/.env.example` to `ai-service/.env` (also git-ignored) and set:

```text
GEMINI_API_KEY=<your-key>
INTERNAL_TOKEN=<the same shared secret>
```

### 3. Install dependencies (first time only)

From `ai-service/`:

```bash
python -m venv .venv
```

```powershell
.venv\Scripts\python -m pip install -r requirements.txt
```

macOS or Linux: `.venv/bin/python -m pip install -r requirements.txt`

From `frontend/`:

```bash
npm install
```

### 4. Start all three, each in its own terminal

**Backend first**, from `backend/`. The first start creates the schema and loads the CSVs into empty tables. Allow about a minute on a cold Neon database.

PowerShell:

```powershell
mvn spring-boot:run "-Dspring-boot.run.profiles=local"
```

bash:

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=local
```

**AI service**, from `ai-service/`:

```powershell
.venv\Scripts\python -m uvicorn app.main:app --reload --port 8000
```

macOS or Linux: `.venv/bin/python -m uvicorn app.main:app --reload --port 8000`

**Frontend**, from `frontend/`:

```bash
npm run dev
```

### 5. Open it

| What | Where |
|---|---|
| Customer app | http://localhost:5173 |
| Back-office | http://localhost:5173/backoffice (enter your passcode) |
| Backend health | http://localhost:8080/actuator/health |
| AI service health | http://localhost:8000/health |

The browser only talks to the Vite server, which proxies `/api` to Spring.

## Try it

**Advisor.** Open the customer app, click **Talk to the advisor** and send:

```text
I run a kirana store in Ludhiana, 3 staff, one shop, no GST
```

**KYC.** Specimen documents are in `data/kyc_documents/`. Each applicant has its own expected verdict, listed in `backend/src/test/resources/kyc/expected-verdicts.json`. The order's GSTIN must match the applicant's documents, or the profile check fails. For example:

| Applicant | Expected result |
|---|---|
| K03 | Verified |
| K11 | Action required: address proof too old |
| K06 | Rejected |
| K04 | GST certificate too blurry to read |

**Tracker demo controls.** With `demo-mode: true`, open `/track/<orderId>?demo=1` to move an order forward or put it on hold. No field system is connected, so this is the only way an order moves past install scheduling.

## Tests

| Suite | Command | Run from | Passing |
|---|---|---|---|
| Backend (JUnit) | `mvn clean test` | `backend/` | 480 |
| AI service (pytest) | `.venv\Scripts\python -m pytest -q` | `ai-service/` | 146 |
| Frontend (Vitest) | `npm run test` | `frontend/` | 163 |

These need no database, network or Gemini key. The AI service tests use a fake model. Frontend build: `npm run build`.

Retrain the propensity model from `ai-service/`, after `pip install -r ml/requirements.txt`:

```bash
.venv/Scripts/python ml/train_propensity.py
```

Same seed, same metrics. On 5-fold cross-validation the AUC is 0.699, and the top 20% of leads by score hold 37.5% of activations. See [the model report](ai-service/ml/REPORT.md).

## Privacy and security

- **Consent:** KYC can't start without per-purpose consent, based on a versioned notice in English and Hindi. Withdrawing deletes the extracted data and check results.
- **Data minimisation:** raw images are never stored; only the extracted fields are kept.
- **Masking:** GSTIN, Udyam and ID numbers are masked in API responses and logs. Logs carry no chat text or extracted values.
- **Secrets:** kept in git-ignored files. Spring and the AI service authenticate with a shared token, and only the AI service holds the Gemini key.
- **External AI:** chat text, the business profile and document images go to the Google Gemini API.
