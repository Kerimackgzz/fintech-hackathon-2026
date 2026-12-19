# BSMT Hackathon financial analysis platform

This MVP was developed in collaboration with Pro Sicht. It has two dashboards.

- **Administrators** manage companies, fill forms from documents, review financial reports, track investments and financial structure, generate presentations, handle premium requests and inspect logs.
- **Company users** view their own company details and financial reports, request premium features, receive notifications and access expert analysis according to their permissions.

All companies, reports, bank details, projects, receivables and subscriptions are fictional examples created for the judges’ demo. The prototype lacks production-grade encryption for sensitive data. Use sample records only.

## Run the demo

Start in `hackhathonkonu2-main/`. Open two terminals and use the first for the API.

```powershell
cd Fintech\backend
python -m pip install -r requirements.txt
python -m uvicorn main:app --host 127.0.0.1 --port 8001
```

Use the second terminal for the front end.

```powershell
cd Fintech\frontend
python -m http.server 5500
```

Open the following address in your browser.

```text
http://127.0.0.1:5500/index.html
```

The front end defaults to `http://localhost:8001`. To override the API address, run this in the browser console.

```js
localStorage.setItem("apiBaseUrl", "http://127.0.0.1:8001")
```

### Local demo accounts

| Role | Email | Password | Access |
| --- | --- | --- | --- |
| Admin | `admin@prosicht.com` | `admin123` | All admin pages and approval workflows |
| Company user | `user@firma.com` | `user123` | Approved company account |
| Pending user | `pending@firma.com` | `user123` | Waiting for admin approval |

## Demo walkthrough

1. Sign in as an administrator.
2. On the companies page, create, inspect, edit and delete a sample record. Try the map and table export.
3. Open a company, upload a sample document and review the fields filled by OCR and AI.
4. Generate a Markdown analysis on the financial report page.
5. Review the three banks, receivables, cash flow and projects on the financial status page.
6. Download a `.pptx` file from the presentation page.
7. Sign in as a company user. Open the locked expert opinion feature and request premium access.
8. Approve the request as an administrator and check the user notification.

## Implementation

The front end uses HTML, Tailwind via CDN, vanilla JavaScript, Chart.js, Lucide, Leaflet and PptxGenJS. The backend uses FastAPI, SQLAlchemy, SQLite and python-pptx. Ollama provides local model inference.

| Path under `Fintech/` | Responsibility |
| --- | --- |
| `frontend/admin/` and `frontend/user/` | Separate dashboard layouts and pages |
| `frontend/js/api.js` | API requests with mock responses on failure |
| `backend/main.py` | Authentication, role checks, company and financial data, subscriptions, notifications, logs, OCR, AI and presentation endpoints |
| `backend/database.py` | SQLAlchemy models, indexes and seed data |
| `backend/services.py` | Document parsing, analysis and slide generation |
| `backend/fintech.db` | SQLite storage |
| `backend/logs/api.log` | File logs alongside the database `logs` table |

### Access and reporting

Admin endpoints require the admin role. Company users can access only their own company data. Registration and premium access follow approval workflows. Admins receive a notification for each premium request, and users receive the decision.

The dashboards include tables, charts, KPI cards, theme switching, responsive layouts and permission-based controls. The group view lets users select companies under a holding company and switch between individual and consolidated metrics. The backend stores groups and the browser calculates the consolidated demo view. Tables export to CSV and support Excel when the `XLSX` library is available.

## AI and document processing

The demo uses three short, repeatable prompt workflows that share company data.

### Financial analysis

The prompt asks the model to act as a Turkish financial analyst. It receives the company name, sector, history, financial summary, banking information, pending and completed collections, cash flow, payable and receivable maturities, and projects.

The service calculates liquidity, debt-to-equity balance, profit margin, receivables at risk and net cash flow. The Markdown report covers strengths, weaknesses, risks, liquidity, debt and equity, and recommendations. Each recommendation should relate to a specific figure or risk.

The service removes `<think>...</think>` blocks from Ollama output. On a timeout or service failure it generates a report from the calculated figures under the same headings, so presentation export can continue.

### Document extraction

Users upload a PDF or image of a trade registry record, tax certificate, contract or similar document. The prompt requests JSON only. Fields include company name, tax number, registration number, industry, representative, phone, email, address, founding date, estimated revenue and contract type.

The form highlights extracted fields and keeps them editable. This hackathon implementation includes fallback behavior. A dedicated OCR or document processing service could improve accuracy.

### Presentation generation

The presentation service reuses the latest analysis or generates one from the same financial data. It converts Markdown headings into slide sections with `python-pptx` and includes financial figures, bank and credit limits, ratios, capital structure and analyst commentary. When the model is unavailable it uses the fallback report.

### Logging and reliability

Set `OLLAMA_MODEL` to override the backend default. Model calls record the model, prompt summary, `responseTimeMs`, outcome, output length and company. OCR, analysis and slide generation have separate event types. Authentication, company operations, premium requests, page visits, client events and errors are also logged. Controlled fallback responses keep the demo usable during service failures.

### Database performance

SQLite indexes cover user roles, company status, names and tax numbers, report company IDs, log types and dates, premium status and notification read flags. The backend paginates company lists. Lightweight migrations in `main.py` add columns and indexes to the existing SQLite file while preserving records.

## Judging and delivery

The walkthrough demonstrates role-based functionality, dashboard design, AI integration, logging and storage. Include a live demo or screen recording with the submission. Prepare a separate five-to-seven-slide competition deck in addition to the in-app export. Give the judges access to the repository.
