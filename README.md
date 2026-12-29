# GlycoBrief

**Diabetes consultation readiness · Team CareCue · Healthathon UC2**

[Open the demo](https://uc2-consultation-readiness.onrender.com/) · [View the presentation](presentation/GlycoBrief_Deck.pptx) · [Solution overview](presentation/GlycoBrief_Solution_Slide.pptx) · [Run locally](#run-locally) · [Technical reference](docs/technical-reference.md)

GlycoBrief helps diabetes clinics answer two questions before an appointment. **What changed since the last visit? Which results have been verified?** Patients send readings and reports from their phones. The clinic team checks the evidence and prepares a one-page brief for the doctor.

The web app displays **UC2 Consultation Readiness** on the home page and **UC2 Care** at sign-in.

![Clinic overview showing patients who need attention, the reasons for each flag, pending uploads and upcoming appointments](docs/screenshots/overview.png)

## Follow a patient through the demo

Use the [hosted demo](https://uc2-consultation-readiness.onrender.com/) or a fresh [local demo](#run-locally). The sample accounts share the password `demo1234`. Use fictional information only. The hosted demo is shared, so its appointments and reports may differ from a fresh local run.

| Role | Sign in with | What to try |
| --- | --- | --- |
| Patient | `P-1001` | Open **Patient app → My reports** to find Ramesh Kumar’s lipid profile. Check **Appointments** for his next visit. |
| Clinic team | `CLN-TNSQ01` | Use **Clinic sign in**. On **Overview**, select **View reason** next to Ramesh, then inspect his pending report. |
| Doctor | `CLN-PRYA27` | Use **Clinic sign in** as Dr. Priya Nair to open a brief the clinic team has sent. |

### Prepare and open a brief

1. As the clinic team, open **Briefs** and select **Prepare brief** for Ramesh’s 10:00 AM appointment. A fresh demo creates this appointment on the day the database is seeded.
2. Compare the latest HbA1c result with the previous one. Notice that the pending lipid report appears as an item awaiting verification. Its values stay out of the brief until the team reviews them.
3. Select **Send to doctor**, check the patient and appointment, then select **Send brief**.
4. Sign out and sign in as the doctor. Select **Call** in today’s queue and confirm patient ID `P-1001` and date of birth **15 March 1967**. Open the brief to see changes since the last visit, lab trends, medicines and outstanding tests.

<details>
<summary>View the patient’s mobile home screen and the doctor’s consultation brief</summary>

### Patient app

<img src="docs/screenshots/patient.png" alt="Mobile patient home with a pending lipid profile report and a confirmed appointment" width="300">

### Doctor dashboard

![Doctor dashboard with Ramesh’s verified results, trends, medicine history and one pending item](docs/screenshots/doctor.png)

</details>

## How the clinic uses GlycoBrief

| Workflow | What the application does |
| --- | --- |
| Prioritize follow-up | Seven configurable checks identify late refills, fewer glucose logs, stalled HbA1c improvement, missed visits, overdue screenings, hypoglycaemia and emergency visits. Each flag shows its reasons. |
| Verify uploads | Staff compare readings, prescriptions, lab reports and medicine bills with the original files. The app suggests values from readable reports and tracks corrections, rejections and requests for clearer copies. |
| Coordinate appointments | Patients book available slots. Staff can preview which bookings a doctor’s absence would affect and send rescheduling messages. |
| Track ordered tests | Staff set due dates and instructions. Patients receive in-app reminders and can attach outside results to an order. The clinic can also receive results through an authenticated lab endpoint. |
| Preserve the handoff | Each sent brief retains its original contents. The doctor can see when new verified information arrives, acknowledge the brief and print it on A4. |

## Run locally

Clone the repository and enter the project directory.

```sh
git clone https://github.com/shadazeem4/Health-a-thon-Project.git
cd Health-a-thon-Project
```

### Docker

For a self-contained demo, build the frontend and API into one image. The command below binds the app to your computer and discards demo data when the container stops.

```sh
docker build --build-arg VITE_PUBLIC_DEMO=1 -t glycobrief .
docker run --rm -p 127.0.0.1:8000:8000 -e APP_ENV=dev -e UC2_SEED_DEMO=1 glycobrief
```

Open [GlycoBrief](http://localhost:8000/) or the [interactive API documentation](http://localhost:8000/docs).

### Development

Use Python 3.13 and Node.js 22.12+ with npm. The development server proxies `/api` to FastAPI. No external service credentials are required for the walkthrough.

**macOS or Linux** — From the repository root, run the startup script. It installs missing dependencies and starts both servers.

```bash
UC2_SEED_DEMO=1 ./start.sh
```

**Windows PowerShell** — Start the API in one terminal. The extra `tzdata` package supplies the clinic’s Asia/Kolkata time zone on Windows.

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt tzdata
$env:UC2_SEED_DEMO = "1"
.\.venv\Scripts\python.exe -m uvicorn app.main:app --port 8000
```

In a second PowerShell terminal, start from the repository root.

```powershell
cd frontend
npm ci
npm run dev
```

Open the [patient app](http://localhost:5173/patient) or [clinic sign-in](http://localhost:5173/care-team/login). The [API docs](http://localhost:8000/docs) run on port 8000.

**Demo data** loads only when the database has no patients. To start with an empty clinic, omit `UC2_SEED_DEMO` on the first run. Local development stores the database in `backend/uc2.db` and uploaded files in `backend/storage/`.

## Architecture

The [React frontend](frontend/src) uses Vite and Tailwind CSS. [FastAPI](backend/app/main.py) handles authentication, access checks and workflows. SQLite stores structured records and audit events, while uploaded documents live in a separate file store. The [Docker image](Dockerfile) serves the built frontend and API at one address.

| Area | Implementation |
| --- | --- |
| Risk flags and thresholds | [Detection rules](backend/app/detection.py) · [Thresholds](backend/app/config.py) |
| Document processing | [Extraction pipeline](backend/app/extraction/) · [Validation rules](backend/config/extraction_rules.json) |
| Scheduling and lab orders | [Appointments](backend/app/appointments.py) · [Orders](backend/app/orders.py) · [Test catalog](backend/config/test_orders.json) |
| Consultation briefs | [Brief builder](backend/app/brief.py) · [Brief rules](backend/config/brief_rules.toml) · [Printable view](frontend/src/components/ConsultationBrief.jsx) |
| Data and access | [Migrations](backend/app/migrations/) · [Access checks](backend/app/deps.py) · [FHIR export](backend/app/fhir.py) |

See the [technical reference](docs/technical-reference.md) for workflow details, API routes, storage and deployment settings.

## Verification

Run the [backend tests](backend/tests/) from `backend/` using the project’s virtual environment.

```bash
.venv/bin/python -m pytest -q
```

On Windows, use `.\.venv\Scripts\python.exe -X utf8 -m pytest -q`. For the frontend, run these commands from `frontend/` after installing dependencies.

```sh
npm run lint
npm run build
```

## Prototype scope

- **Clinical review** — The risk flags and brief use configurable rules. The prototype does not diagnose conditions or recommend treatment.
- **Document processing** — The server reads embedded PDF text locally. Setting `SARVAM_API_KEY` enables external OCR for scans and photos. Without a key, staff review those files manually.
- **Record exchange** — The ABHA consent workflow uses a simulated ABDM gateway. The read-only FHIR R4 export covers orders, verified results and document references.
- **Demo hosting** — The [Render configuration](render.yaml) enables example accounts and displays one-time codes on screen. Use synthetic data only. SMS, WhatsApp and email delivery are simulated.
