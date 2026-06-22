<div align="center">

# 🏦 PayAlert — Intelligent Document Processing & Mass Wire Transfer Platform

**End-to-end automation pipeline: scanned banking documents → OCR intelligence → structured data → mass wire transfers**

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/) &nbsp; [![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/) &nbsp; [![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/) &nbsp; [![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/) &nbsp; [![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/) &nbsp; [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/) &nbsp; [![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)

[![Tesseract](https://img.shields.io/badge/Tesseract_OCR-4.0-00A4EF?style=for-the-badge&logo=google&logoColor=white)](https://github.com/tesseract-ocr/tesseract) &nbsp; [![React Router](https://img.shields.io/badge/React_Router-7-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)](https://reactrouter.com/) &nbsp; [![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)](https://www.chartjs.org/) &nbsp; [![Zustand](https://img.shields.io/badge/Zustand-5-443E38?style=for-the-badge&logo=react&logoColor=white)](https://github.com/pmndrs/zustand)

</div>

---

<a id="table-of-contents"></a>
## 📋 Table of Contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [System Architecture](#system-architecture)
- [Data Pipeline](#data-pipeline)
- [Project Breakdown](#project-breakdown)
  - [🧠 DocumentProcessing-1 — OCR Engine](#dp1-ocr-engine)
  - [👁️ Watcher — Automated Ingestion Daemon](#watcher-daemon)
  - [⚙️ BVM — Backend API & Database](#bvm-backend)
  - [🎨 FVM — Frontend Dashboard](#fvm-frontend)
- [API Endpoints](#api-endpoints)
- [Tech Stack](#tech-stack)

---

<a id="overview"></a>

## 🔍 Overview

**PayAlert** (formerly branded as FVM) is a complete **banking document processing & payment execution platform** built for **Wafabail**, a Moroccan financial institution. It automates the entire lifecycle from physical document scanning to executed wire transfers — eliminating manual data entry, reducing processing latency, and providing full auditability.

The system is composed of **four loosely-coupled services** that work in concert:

| Service | Language | Role |
|---|---|---|
| **DocumentProcessing-1** | Python (Flask) | OCR engine with template-based field extraction |
| **Watcher** | Python (asyncio) | Real-time filesystem daemon for auto-ingestion |
| **BVM** | TypeScript (Node.js/Express) | REST API + PostgreSQL persistence layer |
| **FVM (PayAlert)** | TypeScript (React 19) | Responsive dashboard UI |

The platform handles **two parallel business domains**:

1. **📄 Factures & Invoices (Document Workflow):** Scanned invoices are OCR-extracted, reviewed through a structured workflow (New → Pending → Approved/Rejected), and tracked with departmental assignment, payment status, and email notifications.
2. **💰 Virements (Wire Transfers):** Individual transfer orders (virements) with full beneficiary details (RIB, contract number, amount) are created individually or in bulk via **Virement de Masse** — grouped transfers sharing a batch identifier (SIMT) for simplified execution tracking.

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

<a id="screenshots"></a>

## 📸 Screenshots

### Virement Orders — Individual Transfer Management
<p align="center">
  <img src="screenshots/Ordres Virements.png" width="80%" alt="Virement Orders">
</p>

### Mass Virements — Bulk Transfer Dashboard
<p align="center">
  <img src="screenshots/Virements de masse.png" width="80%" alt="Virements de Masse">
</p>

### Virement de Masse Detail — Batch Overview with Shared Table
<p align="center">
  <img src="screenshots/Virement masse detail.png" width="80%" alt="Virement de Masse Detail">
</p>

### Statistics & Analytics — Charts & KPIs
<p align="center">
  <img src="screenshots/Statistics.png" width="80%" alt="Statistics Dashboard">
</p>

### OCR Document Processor — Template Dashboard & Image Processing
<p align="center">
  <img src="screenshots/OCR Document Processor.png" width="80%" alt="OCR Document Processor Dashboard">
</p>

### OCR Template Editor — Visual Region Definition
<p align="center">
  <img src="screenshots/OCR_DP_Template.png" width="80%" alt="OCR Template Editor">
</p>

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

<a id="system-architecture"></a>

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        PHYSICAL SCANNER / DROP FOLDER                        │
│                    \\10.0.0.198\Virement Masse (network share)               │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │ Scanned images (BP-*.jpg)
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      WATCHER (Python/asyncio)                       │   │
│  │                                                                     │   │
│  │  watchdog FSEvent → asyncio.Queue → Worker (throttled + async)     │   │
│  │                                                                     │   │
│  │  ╔═══════════════════════════════════════════════════════════╗      │   │
│  │  ║ ① Template validation (GET /api/templates)               ║      │   │
│  │  ║ ② Image OCR (POST /api/process_image_upload)            ║      │   │
│  │  ║ ③ Data extraction (8 fields parsed)                      ║      │   │
│  │  ║ ④ Virement creation (POST /api/virements/virement)       ║      │   │
│  │  ╚═══════════════════════════════════════════════════════════╝      │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                  │                                          │
│                    ┌─────────────┴─────────────┐                            │
│                    ▼                           ▼                            │
│  ┌──────────────────────────┐   ┌──────────────────────────┐                │
│  │  DOCUMENT PROCESSING-1   │   │     BVM BACKEND API      │                │
│  │  (Python/Flask)          │   │  (Node.js/Express/TS)    │                │
│  │                          │   │                          │                │
│  │  ╔══════════════════════╗│   │  ╔══════════════════════╗│                │
│  │  ║ Template management  ║│   │  ║ User/Auth management ║│                │
│  │  ║ Image alignment      ║│   │  ║ Facture CRUD         ║│                │
│  │  ║ (ORB feature match)  ║│   │  ║ Invoice CRUD + email ║│                │
│  │  ║ Tesseract OCR        ║│   │  ║ Virement CRUD        ║│                │
│  │  ║ Field extraction     ║│   │  ║ VirementDeMasse CRUD ║│                │
│  │  ╚══════════════════════╝│   │  ║ Department management║│                │
│  │  Port: 56834              │   │  ╚══════════════════════╝│                │
│  └──────────────────────────┘   │  Port: 38164 / 12346      │                │
│                                  │                          │                │
│                                  └──────────┬───────────────┘                │
│                                             │                                │
│                                             ▼                                │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    FVM FRONTEND (React 19)                          │   │
│  │                                                                     │   │
│  │  ╔═══════════════════════════════════════════════════════════╗      │   │
│  │  ║ Admin Dashboard    │  User Invoices    │  Virements UI   ║      │   │
│  │  ║ • User management  │  • Invoice CRUD   │  • Virement list ║      │   │
│  │  ║ • Department CRUD  │  • Payment toggle  │  • Bulk transfer ║      │   │
│  │  ║ • Login/Auth       │  • Charts/stats   │  • SIMT tracking ║      │   │
│  │  ║                    │  • Email notifs   │  • RIB validation║      │   │
│  │  ╚═══════════════════════════════════════════════════════════╝      │   │
│  │  Tailwind CSS v4 | Zustand | Chart.js | React Router 7              │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

<a id="data-pipeline"></a>

### End-to-End Data Flow

```
Physical Document (scanned)
        │
        ▼
┌──────────────────────────────────────────────────────────────────┐
│                    AUTOMATED PIPELINE                             │
│                                                                   │
│  Scan drop  ──→  Watcher detects ──→  OCR Engine ──→  Extract    │
│  (incoming/)     (watchdog)         (Tesseract)      8 fields    │
│                                                                    │
│  Extract ──→  Persist to DB ──→  Available in UI ──→  Execute    │
│  fields       (PostgreSQL)       (FVM dashboard)     Transfer    │
└──────────────────────────────────────────────────────────────────┘
```

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

<a id="project-breakdown"></a>

## 🧩 Project Breakdown

---

<a id="dp1-ocr-engine"></a>

### 🧠 DocumentProcessing-1 — OCR Engine

A **Flask-based OCR web application** that extracts structured data from scanned documents using **Tesseract OCR** with a **template-based region extraction** approach.

**Key Capabilities:**

- **Template System:** Define rectangular regions on a reference document image — each region corresponds to a field (e.g., "Facture Number", "Montant", "RIB"). Templates stored as JSON in `Data/` with pixel coordinates per field.
- **Visual Template Editor** (`seg.py`): A Tkinter GUI for click-and-drag region selection with color-coded fields, rename/delete support, and relative coordinate mode.
- **Image Alignment** (`align_image.py`): Uses **OpenCV ORB feature detection + homography** to align skewed or misaligned scans to the reference template — compensates for scanner distortion.
- **OCR Pipeline** (`ocr_processor.py`): Resizes input to match template dimensions, crops each region, runs Tesseract with `--psm 6`, then applies field-specific post-processing (date extraction via regex, amount parsing, whitespace normalization).
- **Web Interface** (`wa.py`): Flask app on port **56834** with a full dashboard for managing templates, processing single/all images, and viewing results.

**Templates include:** `Origine` (8 fields — the primary production template), `Default`, `VM`, `AA`, `loaitest`, and several test templates.

```python
# Template JSON structure
{
  "image_path": "Data\\Origine_ref.jpg",
  "image_size": [829, 1280],
  "selections": {
    "Facture Number": {"color": "purple", "coords": [309, 907, 387, 939]},
    "Montant":        {"color": "blue",   "coords": [632, 691, 726, 741]},
    "N_Contrat":      {"color": "green",  "coords": [...]},
    "Nom du bénéficiaire": {...},
    "Ordre de Virement":   {...},
    "RIB du bénéficiaire": {...},
    "date émission":       {...},
    "N_Reglement":         {...}
  }
}
```

| Component | Technology | Purpose |
|---|---|---|
| Framework | Flask | HTTP server & routing |
| OCR Engine | Tesseract (pytesseract) | Text extraction from image regions |
| Image Processing | OpenCV + Pillow | Image alignment, resizing, cropping |
| Segmentation GUI | Tkinter | Visual template creation |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

<a id="watcher-daemon"></a>

### 👁️ Watcher — Automated Ingestion Daemon

A **lightweight, async filesystem daemon** that bridges the physical scanner output to the digital pipeline. Built on Python's `asyncio` with `watchdog` for OS-level filesystem events.

**Key Capabilities:**

- **Zero-Polling Detection:** Uses OS-native filesystem events (inotify/FSEvents/ReadDirectoryChangesW) via `watchdog` — no CPU-wasteful polling.
- **Async-First Architecture:** Single-threaded concurrent I/O with `asyncio` + `aiohttp` — handles HTTP calls without blocking.
- **Production Safeguards:**
  - Partial write guard (waits up to 20s for complete file flush)
  - Per-file throttle (5s cooldown prevents duplicate processing)
  - 3-retry resilience with exponential backoff on network failures
  - Graceful degradation (`'NON-LU'` sentinel for unreadable fields)
- **Template Pre-Flight:** Validates OCR template existence before dispatching — writes error notifications to `public/notification.json` on failure.
- **Dual Backend Integration:** Sends images to the OCR engine (`:56834`) and posts extracted data to the virement API (`:12346`).

```python
# Runtime stats
Dependencies:    2 packages (aiohttp, watchdog)
Lines of code:  ~300 (single file)
Throughput:     Event-driven, async concurrent
```

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

<a id="bvm-backend"></a>

### ⚙️ BVM — Backend API & Database

A **Node.js/Express/TypeScript REST API** with **Prisma ORM** over **PostgreSQL** — the central data authority for documents, invoices, transfers, and user management.

**Key Capabilities:**

- **Dual Auth System:** JWT-based authentication with **Admin** and **User** roles — 1000h token expiry, bcrypt password hashing, role-specific middleware guards.
- **Document Workflow (Factures):** Store OCR-extracted JSON fields + image, lifecycle management (New → Pending → Approved/Rejected), field editing post-extraction.
- **Invoice Management:** Full CRUD with departmental assignment, due date tracking, payment status, and **auto-email notifications** via Nodemailer (SMTP).
- **Virement System:**
  - **Individual Virements:** Single transfer orders with full beneficiary details (RIB, contract, amount, etc.)
  - **Virement de Masse:** Batch grouping of multiple virements under a shared SIMT identifier — many-to-many relationship via implicit join table
  - **Linkage Intelligence:** Prevent deletion of virements linked to active batch groups, query unassigned virements, check linkage status
- **Department Management:** CRUD with integrity constraints (prevents deletion of departments with active users/invoices).
- **File Upload:** Multer-based image upload to `uploads/Images/` with 5MB limit and MIME validation.

**Database — 7 Models:**

```
admins ────────┬── JWT auth (super-admin accounts)
departments ───┼── Organizational units
users ─────────┼── Belongs to department, has type (INVOICE_USER / DEPARTMENT_HEAD_USER)
invoices ──────┼── Belongs to user + department, due date, payment tracking, email notifications
factures ──────┼── OCR-extracted JSON fields + image + status workflow
virement ──────┼── Individual transfers with full beneficiary data + optional image
virement_de_masse ──┬── Batch groups (M:N with virement via implicit join table)
```

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

<a id="fvm-frontend"></a>

### 🎨 FVM — Frontend Dashboard

A **React 19 + TypeScript** single-page application with **Tailwind CSS v4**, **Zustand** state management, and **Chart.js** visualizations — the user-facing interface for the entire platform.

**Key Capabilities:**

- **Dual Auth UI:** Separate login flows for admins (user/department management) and invoice users (invoice creation/tracking) with protected route guards and smart post-login redirects.
- **Admin Dashboard:** Hash-based section navigation for user creation, department CRUD, and system settings. Fully responsive with mobile hamburger menu.
- **Invoice Management:**
  - Create invoices with inline form + existing invoice table
  - Sortable table with column sorting (asc/desc/none)
  - Payment status toggle with visual feedback
  - Near-due notification badge on header
  - Statistics tab with **Pie chart** (paid/unpaid/delayed), **Line chart** (daily payments), **Bar chart** (weekly trends)
- **Virement de Masse Interface:**
  - Three-tab layout: individual virements, bulk transfers, statistics
  - **VirementSharedTable** — fully configurable reusable table with inline editing, anomaly detection (RIB validation), status badges, and delete actions
  - **VirementDeMasseDetail** — batch overview with summary cards, shared table, PDF generation, and image viewer modal
  - **Statistics tab** — Pie chart (status distribution), Line chart (daily orders), Bar chart (weekly trends), KPI stat cards
- **RIB Validator:** Standalone 24-digit Moroccan RIB format validation tool.
- **Theming:** 5 pre-built color themes (default/blue, green, purple, orange, pink) with CSS variable system.
- **Image Viewer:** Full-featured modal with zoom (mouse wheel), pan (drag), and maximize toggle.

| Component | Technology | Purpose |
|---|---|---|
| Framework | React 19 + TypeScript | SPA UI |
| Styling | Tailwind CSS v4 + inline design tokens | Responsive, themed UI |
| State | Zustand 5 (persisted) | Auth state + user session |
| Routing | React Router 7 | SPA navigation |
| HTTP | Axios (3 instances: api, adminApi, userApi) | API communication |
| Charts | Chart.js + react-chartjs-2 | Statistics & analytics |
| Forms | react-hook-form + zod + react-select | Invoice forms, search filters |
| PDF | jsPDF + jspdf-autotable | Virement batch PDF reports |
| Auth | js-cookie + JWT decode | Token storage + client-side validation |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

<a id="api-endpoints"></a>

## 🔌 API Endpoints

### 🧠 DocumentProcessing-1 (Port 56834)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/templates` | List all OCR templates |
| `GET` | `/api/templates/<name>` | Get template data for editing |
| `POST` | `/api/template` | Save a new template |
| `DELETE` | `/api/template/<name>` | Delete a template |
| `GET` | `/api/images` | List unprocessed images |
| `POST` | `/api/process` | Process one image with template |
| `POST` | `/api/process_all` | Process all images with template |
| `POST` | `/api/process_image_upload` | Upload + process image (multipart) |
| `GET/POST` | `/api/default_template` | Get/set default template |

### ⚙️ BVM Backend (Port 38164)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/health` | Health check |

**Users & Factures:**
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/users/login` | User authentication |
| `GET` | `/api/users/departments` | List departments |
| `POST` | `/api/users/factures` | Create facture |
| `GET` | `/api/users/factures` | Get all factures |
| `PATCH` | `/api/users/factures/:id/status` | Update facture status |
| `PATCH` | `/api/users/factures/:id/fields` | Update facture fields |
| `DELETE` | `/api/users/factures/:id` | Delete facture |

**Invoices:**
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/invoices` | Create invoice |
| `GET` | `/api/invoices` | Get all invoices |
| `GET` | `/api/invoices/user/:userId` | Get invoices by user |
| `GET` | `/api/invoices/:id` | Get invoice by ID |
| `PATCH` | `/api/invoices/:id` | Update invoice |
| `DELETE` | `/api/invoices/:id` | Delete invoice |

**Admin:**
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/admin/login` | Admin login |
| `POST` | `/api/admin/add-user` | Create user |
| `GET` | `/api/admin/departments` | List departments |
| `POST` | `/api/admin/departments` | Create department |
| `PUT` | `/api/admin/departments/:id` | Update department |
| `DELETE` | `/api/admin/departments/:id` | Delete department |

**Virements:**
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/virements/virement` | Create virement |
| `GET` | `/api/virements/virement` | List virements |
| `GET` | `/api/virements/virement/:id` | Get virement |
| `PUT` | `/api/virements/virement/:id` | Update virement |
| `PATCH` | `/api/virements/virement/:id/status` | Update status |
| `DELETE` | `/api/virements/virement/:id` | Delete virement |
| `GET` | `/api/virements/unassigned` | Get unassigned virements |

**Virement de Masse:**
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/virement-de-masse` | Create batch group |
| `GET` | `/api/virement-de-masse` | List all batch groups |
| `GET` | `/api/virement-de-masse/:id` | Get batch group |
| `PUT` | `/api/virement-de-masse/:id` | Update batch group |
| `PATCH` | `/api/virement-de-masse/:id/status` | Update status |
| `POST` | `/api/virement-de-masse/:id/virements` | Add virements to group |
| `DELETE` | `/api/virement-de-masse/:id/virements` | Remove virements from group |
| `DELETE` | `/api/virement-de-masse/:id` | Delete batch group |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

---

<a id="tech-stack"></a>

## 🛠️ Tech Stack

### 🧠 DocumentProcessing-1

| Layer | Technology |
|-------|-----------|
| ⚡ **Framework** | Flask (Python) |
| 👁️ **OCR** | Tesseract 4 (pytesseract) |
| 🖼️ **Image Processing** | OpenCV + Pillow |
| 🎨 **GUI Tool** | Tkinter (seg.py) |

### 👁️ Watcher

| Layer | Technology |
|-------|-----------|
| ⚡ **Runtime** | Python 3.10+ (asyncio) |
| 🌐 **HTTP** | aiohttp |
| 📁 **Filesystem** | watchdog |
| 🔄 **Concurrency** | asyncio.Queue |

### ⚙️ BVM

| Layer | Technology |
|-------|-----------|
| ⚡ **Runtime** | Node.js — Express (TypeScript) |
| 🗄️ **ORM** | Prisma with PostgreSQL |
| 🔐 **Auth** | JWT (jsonwebtoken) + bcrypt |
| 📧 **Email** | Nodemailer (SMTP) |
| 📤 **Uploads** | Multer |
| 🏗️ **Build** | ts-node + nodemon |

### 🎨 FVM

| Layer | Technology |
|-------|-----------|
| ⚡ **Framework** | React 19 (TypeScript) |
| 🎨 **Styling** | Tailwind CSS v4 + inline design tokens |
| ⚛️ **State** | Zustand 5 (persisted) |
| 🧭 **Routing** | React Router 7 |
| 📊 **Charts** | Chart.js + react-chartjs-2 |
| 📝 **Forms** | react-hook-form + zod |
| 📄 **PDF** | jsPDF + jspdf-autotable |
| 🌐 **HTTP** | Axios (3 instances) |
| 🏗️ **Build** | Vite |

<p align="right">(<a href="#table-of-contents">back to top</a>)</p>

