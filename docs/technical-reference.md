# GlycoBrief technical reference

[Back to the project](../README.md) · [API explorer](http://localhost:8000/docs) · [Configuration](#configuration) · [Deployment](#deployment)

## Runtime and storage

The browser uses relative `/api` URLs. In development, [Vite](../frontend/vite.config.js) proxies those requests to port 8000. In the container, [FastAPI](../backend/app/main.py) serves both the API and the compiled React application. Deep links such as `/care-team/briefs` resolve to the same frontend entry point.

At startup, the backend applies [schema migrations](../backend/app/migrations/), synchronizes the test catalog, optionally seeds an empty clinic and starts the enabled background jobs. SQLite stores the structured record. The [file store](../backend/app/storage.py) keeps the original documents outside the public web directory.

| Data | Where to look |
| --- | --- |
| Patient records, clinician accounts and assignments | `patients`, `clinical_users`, `care_team_assignments` |
| Measurements and events | `clinical_events`, `lab_reports`, `lab_test_results` |
| Source files, extraction and review | `patient_documents`, `external_reports`, `document_processing`, `extracted_fields`, `validation_issues` |
| Scheduling and handoff | `appointment_slots`, `appointments`, `consultation_briefs` |
| Consent and activity | `consent_requests`, `audit_log` |

### Accounts and permissions

- **Patients** can register in the portal or receive a temporary password from the clinic. The server derives the patient identity for `/api/me/` requests from the session. A temporary password must be changed at first sign-in.
- **Clinic staff** can open patients with active clinic assignments, review uploads and prepare briefs. A clinic administrator can run `python -m app.accounts add-team` from the backend environment to create a team login.
- **Doctors** manage their consultation hours and receive briefs addressed to them. The doctor must confirm the patient ID and either date of birth or age before reading the clinical details.

[Authentication](../backend/app/routers/auth.py) uses HttpOnly session cookies. The server stores hashed session tokens and scrypt password hashes. [Access checks](../backend/app/deps.py) run on the server. Report preview links are short-lived and scoped to the requesting clinician.

## From upload to reviewed record

1. **Submission.** The [patient portal](../frontend/src/pages/Portal.jsx) accepts prescriptions and lab reports through `POST /api/me/reports`. Patients can also upload against a specific test order, submit a meter reading with a photo, or send a medicine bill.
2. **Extraction.** The [pipeline](../backend/app/extraction/pipeline.py) reads PDF text locally with `pypdf`. When OCR is enabled, the server sends photos and scanned pages that need recognition to Sarvam Vision. Without the key, those pages require manual review.
3. **Validation.** The [extraction rules](../backend/config/extraction_rules.json) guide parsing and checks for missing units, unexpected values, ambiguous dates, duplicates and conflicting results. Reviewers can inspect the source page and line behind a suggestion.
4. **Review.** Staff compare the suggestion with the source document, save corrections or request a replacement. For an outside test, the reviewed value and its source link are saved together. A same-patient constraint prevents a result from referencing another patient’s report.
5. **History.** Lab charts retain the reporting lab’s units and reference ranges. A missing range stays unspecified. The [report linking service](../backend/app/report_links.py) also supports attaching a source file to a manually entered value and records subsequent link changes.

Medicine bills have a separate decision. A pending bill pauses the refill check. Approval confirms the refill using the purchase date when available, otherwise the upload date. Rejection records a reason and leaves the refill outstanding.

## Follow-up rules

The [detector](../backend/app/detection.py) evaluates seven checks. These are the prototype’s [configured defaults](../backend/app/config.py). Each result includes the evidence behind the flag.

| Priority | Rule |
| --- | --- |
| High priority | A recorded hypoglycaemia event in the last 90 days, or an emergency visit since the last clinic visit within the 90-day lookback. |
| Worsening since last visit | Two or more of the five follow-up signals below. |
| Watch | One follow-up signal without a high-priority event. |

The five follow-up signals cover a refill at least 10 days late, a drop of at least 40% in logging across consecutive 60-day windows, stalled HbA1c improvement, a missed appointment and an overdue screening. The [detection tests](../backend/tests/test_detection.py) cover individual checks and their combinations.

## Scheduling and test orders

[Appointment booking](../backend/app/appointments.py) checks and reserves a slot in one transaction. A competing request for an occupied slot receives HTTP 409. The clinic displays times in Asia/Kolkata. When staff block time, the server previews affected bookings and checks the plan again at confirmation. Affected bookings remain available for rescheduling.

The [test catalog](../backend/config/test_orders.json) defines units, instructions, plausible ranges and reminder intervals. By default, a test is due three days before the next appointment. Without an appointment the team selects a due date. The hourly reminder job checks for items due in seven, three or one day and for overdue items.

| Operation | Endpoint |
| --- | --- |
| Check available appointments | `GET /api/me/appointments/slots` |
| Book a slot | `POST /api/me/appointments` |
| Preview a doctor’s absence | `POST /api/doctors/{doctor_id}/unavailability/preview` |
| Place an order | `POST /api/patients/{patient_id}/test-orders` |
| Attach an outside result | `POST /api/me/test-orders/{item_id}/upload` |
| Receive a clinic lab result | `POST /api/internal/lab-results` |
| Export the patient’s test bundle | `GET /api/patients/{patient_id}/fhir/Bundle` |

The lab endpoint checks the `X-Service-Token` header against `LAB_SERVICE_TOKEN`. It returns HTTP 503 if the integration is unconfigured. A matched result can be verified automatically when it passes the lab checks. Unexpected units, out-of-range values and unmatched results need staff attention.

The [FHIR view](../backend/app/fhir.py) maps orders to `ServiceRequest`, verified results to `Observation`, and linked reports to `DocumentReference`. Pending and rejected uploads are excluded from observations. The [ABDM simulator](../backend/app/abdm_mock.py) uses fictional external records to demonstrate consent requests, approvals, denials and expiry. It makes no live ABDM connection.

## Consultation briefs

The [brief builder](../backend/app/brief.py) uses [configurable rules](../backend/config/brief_rules.toml) to assemble a draft for an appointment. The clinic preview, doctor view and print layout share the same [React component](../frontend/src/components/ConsultationBrief.jsx).

| Step | Endpoint |
| --- | --- |
| Check appointment readiness | `GET /api/clinic/briefs/today` |
| Create or open a draft | `POST /api/appointments/{appointment_id}/brief/draft` |
| Pin or hide lines and edit the note | `PATCH /api/briefs/{brief_id}` |
| Send a version to the doctor | `POST /api/briefs/{brief_id}/send` |
| Read the doctor’s queue | `GET /api/doctor/queue` |
| Call the patient | `POST /api/doctor/briefs/{brief_id}/call` |
| Verify identity | `POST /api/doctor/briefs/{brief_id}/confirm-identity` |
| Read the sent version | `GET /api/doctor/briefs/{brief_id}` |
| Check for later verified data | `GET /api/doctor/briefs/{brief_id}/updates` |

Each draft carries a row version to detect conflicting edits. The sent version freezes the data cutoff, key measurements, changes since the prior visit, medicines, tests, attention items and team note. A new version supersedes the earlier one without rewriting it. The doctor can acknowledge the brief and complete the consultation. The [brief tests](../backend/tests/test_brief.py) cover identity checks, versioning, incomplete records and later updates.

## Configuration

The [settings module](../backend/app/settings.py) reads environment variables. The [Bash launcher](../start.sh) also loads a local `backend/.env` file. When starting Uvicorn directly, set the variables in the shell before launching it.

| Setting | Behavior |
| --- | --- |
| `APP_ENV` | Defaults to `dev`. Production mode uses secure cookies and requires HTTPS for normal sign-in. |
| `UC2_SEED_DEMO=1` | Loads fictional patients and appointments when the database has no patients. Existing appointments keep their original dates. |
| `VITE_PUBLIC_DEMO=1` | Frontend build setting that shows sample sign-ins on the home page. It does not create accounts. |
| `UC2_SHOW_CODES=1` | Displays one-time codes on screen in the hosted demo. Development mode already displays them. |
| `UC2_DB_PATH`, `UC2_STORAGE_DIR` | Override the SQLite file and document storage directory. Set both to unused paths for a separate demo. |
| `SARVAM_API_KEY`, `SARVAM_LANGUAGE` | Enable external OCR and choose its language. The default language is `en-IN`. |
| `UC2_EXTRACTION_SWEEP=off`, `UC2_REMINDERS=off` | Disable the extraction startup worker or the hourly reminder job, respectively. |
| `LAB_SERVICE_TOKEN`, `DEMO_MODE` | Configure lab authentication. Set `DEMO_MODE=0` to hide the lab simulator in development. |
| `SITE_URL` | Public base URL for canonical links and the sitemap. |
| `UC2_BACKUP_URL`, `UC2_BACKUP_KEY`, `UC2_BACKUP_BUCKET` | Configure optional Supabase Storage backups. The default private bucket is `uc2-backup`. Keep the key on the server. |

## Deployment

The [Render Blueprint](../render.yaml) uses the [Dockerfile](../Dockerfile) to serve a single demo instance. It checks `/robots.txt` for availability and stores data under `/tmp`. Set `SITE_URL` to the deployment’s HTTPS address. The default demo settings expose sample logins and on-screen verification codes.

For a persistent Docker deployment, mount a volume at `/data`. On ephemeral storage, the optional [backup service](../backend/app/backup.py) copies the SQLite database and uploads to a private bucket. When no local database exists, startup attempts to restore the saved copy. Changes made after the last successful snapshot may be lost.

Use synthetic data for demonstrations. The prototype uses one SQLite-backed service, simulated outbound messaging and a mock consent gateway.
