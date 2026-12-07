<div align="center">

<img src="public/logo.jpeg" alt="FieldSync Logo" width="110" style="border-radius: 16px;" />

# 🛠️ FieldSync — Offline-First Collaborative Field Inspection PWA

### *Dexie v4 (Schema v5), Yjs CRDT Convergence, 6 MB Chunked Cloudinary Media & 29 Vitest Specs*

[![Production App](https://img.shields.io/badge/Production_App-fieldsyncerode.vercel.app-0F172A?style=for-the-badge&logo=vercel&logoColor=white)](https://fieldsyncerode.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-Tharun4743%2FFieldSync-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Tharun4743/FieldSync)
[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Dexie](https://img.shields.io/badge/IndexedDB-Dexie_v4_(Schema_v5)-10B981?style=for-the-badge)](https://dexie.org/)
[![Yjs](https://img.shields.io/badge/CRDT-Yjs_13.6-F97316?style=for-the-badge)](https://yjs.dev/)
[![Vitest](https://img.shields.io/badge/Vitest-29%2F29_Across_6_Suites-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)](https://vitest.dev/)
[![License](https://img.shields.io/badge/License-Proprietary-EF4444?style=for-the-badge)](LICENSE.md)

[Production Portal](https://fieldsyncerode.vercel.app) • [Workflow Spec](WORKFLOW.md) • [IEEE Report](REPORT.pdf) • [LaTeX Paper](latex/main.pdf) • [Supabase Schema](supabase/schema.sql) • [License](LICENSE.md)

</div>

---

## 1. 📌 Problem Statement & Context

Industrial field engineers inspect substations, telecom towers, factory machinery, and utilities across dead zones with zero cellular coverage:

1. **Silent Data Loss & Last-Write Overwrites**: Standard cloud forms fail offline or silently overwrite collaborative checklist edits once concurrent technicians regain connectivity.
2. **Unreliable Media Uploads Over Weak Connections**: Large field photos and voice memos fail midway unless transferred as resumable byte-range chunks.
3. **Evidentiary Lineage & Bilingual Accessibility Gaps**: Paper clipboards lack immutable audit logs, before/after comparison, digital signatures, and vernacular speech read-aloud for field crews.

---

## 2. 🔍 Existing Solutions & Critical Gaps

| Evaluation Dimension | Paper Checklists | Basic Cached Web Forms | **FieldSync PWA** |
| :--- | :--- | :--- | :--- |
| **Offline Persistence & Migrations** | ❌ Physical clipboards | ⚠️ Volatile cache erased on reload | ✅ **IndexedDB via Dexie.js `^4.4.6` (`Schema v5`, 23 tables) with additive migrations** |
| **Multi-User Edit Convergence** | ❌ Manual paper merge | ❌ Last-write-wins overwrites | ✅ **Per-inspection Yjs `Y.Doc` (`y-indexeddb`) + `/conflicts` adjudication UI (`SUPERVISOR` API)** |
| **Media Upload Resilience** | ❌ Manual PC transfer later | ❌ Full-file single-POST timeouts | ✅ **`6 MB` byte-range resumable Cloudinary uploader (`resumableUpload.ts`) prioritizing voice notes** |
| **Multilingual & Field Accessibility** | ❌ Single-language forms | ⚠️ Online translation only | ✅ **6 offline UI locales (`en`, `ta`, `hi`, `te`, `kn`, `ml`) + Web Speech API TTS read-aloud** |

### ⚠️ Critical Limitations of Existing Alternatives:

- **No Unattended Schema Upgrade Guarantees**: Offline field clients break or lose buffered inspections across app updates unless schema versions (`v1` → `v5`) migrate non-destructively.
- **No Append-Only Evidentiary Lineage**: Ad-hoc sync scripts overwrite entity state without preserving before/after field audit trails or dual technician/customer signatures.

---

## 3. 💡 Proposed Solution & Architectural Innovation

**FieldSync (`erodde`)** is an offline-first **React 19 + Vite 8 + TypeScript 6.0 PWA** backed by **Supabase PostgreSQL (`17` tables)** and **Vercel Serverless APIs (`@vercel/node`)**:

- **Dexie v4 Offline Engine (`src/lib/db/schema.ts`, Schema Version `5`, `23` EntityStores)**: Evolves cleanly across `v1` core entities → `v2` priority/bounds → `v3` `voiceNotes`, `inspectionProgress`, `offlinePackages`, `userSettings` → `v4` `assetScanEvents`, `workEvidence`, `digitalSignatures`, `assetServiceHistory`, `slaTracking` → `v5` `invoices`.
- **Yjs CRDT + Explicit Conflict Resolution (`src/lib/crdt/yjsManager.ts`)**: Maintains per-inspection `Y.Doc` logs synced to `y-indexeddb` and Supabase `yjs_updates`, alongside `GET /api/conflicts` and supervisor-only `POST /api/conflicts/resolve`.
- **Resumable Byte-Range Media Pipeline (`src/lib/media/resumableUpload.ts`)**: Splits queued media into **6 MB chunks** (`CHUNK_SIZE = 6 * 1024 * 1024`) against signed Cloudinary endpoints (`/api/media/sign`, `/api/media/complete`) while prioritizing voice notes ahead of heavier photo uploads.
- **12 Unified Field Workspaces (`InspectionDetailPage.tsx`)**: Organizes `overview`, `checklist`, `measurements`, `evidence` (Before/After), `signature` (dual sign-off), `billing` (invoices & UPI QR via `PaymentQrCard.tsx`), `asset-history`, `sla`, `notes`, `voice`, `photos`, and `history` (audit log).

---

## 4. ⚙️ Technical Approach & System Architecture

### 📐 High-Level Architectural Flowchart:

```mermaid
graph TD
    subgraph Client ["React 19 + Vite 8 + VitePWA (`erodde`)"]
        UI["Role Views & 12 Inspection Workspace Tabs"]
        Dexie["Dexie v4 IndexedDB (`Schema v5` · 23 Stores)"]
        Yjs["Yjs CRDT (`y-indexeddb`) & 6-Lang i18n / TTS"]
        Media["Voice Note Recorder, QR Scanner & `6 MB` Chunker"]
        SW["Workbox Service Worker Offline Shell"]
    end

    subgraph API ["Vercel Serverless API (`api/*.ts`)"]
        SyncPush["`POST /api/sync/push` & `GET /api/sync/pull` / `/status`"]
        ConflictAPI["`GET /api/conflicts` & `POST /api/conflicts/resolve`"]
        MediaSign["`POST /api/media/sign` & `POST /api/media/complete`"]
        HealthAPI["`GET /api/health`"]
    end

    subgraph Cloud ["Cloud Persistence & CDN (`supabase/schema.sql`)"]
        Supabase[("Supabase PostgreSQL (17 Tables, RLS)")]
        Cloudinary["Cloudinary Signed Resumable Media Storage"]
    end

    UI --> Dexie
    UI --> Yjs
    UI --> Media
    Dexie --> SW
    Dexie -->|"Sync Queue + `/api/sync/push`"| SyncPush --> Supabase
    UI --> ConflictAPI --> Supabase
    Media --> MediaSign --> Cloudinary
```

| Subsystem | Verified Stack & Details |
| :--- | :--- |
| **Frontend Stack** | React `^19.2.8`, React Router DOM `^7.18.4`, Zustand `^5.0.15`, Tailwind CSS `^3.4.19`, Vite `^8.3.0`, TypeScript `~6.0.2`, `oxlint ^1.81.0` |
| **Offline & CRDT** | `dexie ^4.4.6` (`Schema v5`, 23 stores), `dexie-react-hooks ^4.4.0`, `yjs ^13.6.32`, `y-indexeddb ^9.0.12`, `vite-plugin-pwa ^1.3.0`, `workbox-window ^7.4.1` |
| **QR, Translation & Audio** | `jsqr ^1.4.0`, `qrcode ^1.5.4`, 6 offline locales (`en`, `ta`, `hi`, `te`, `kn`, `ml`), Web Speech API TTS |
| **Cloud & Serverless** | `@vercel/node ^13.0.1`, `@supabase/supabase-js ^2.117.0`, `pg ^8.23.0` ([`supabase/schema.sql`](supabase/schema.sql), `17` tables) |
| **Engineering Docs & Paper** | [`WORKFLOW.md`](WORKFLOW.md), [`REPORT.pdf`](REPORT.pdf), [`latex/main.pdf`](latex/main.pdf), [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md), [`docs/CRDT_SPECS.md`](docs/CRDT_SPECS.md) |
| **Automated Testing** | `vitest ^5.0.1`, `fake-indexeddb ^6.2.5`, `msw ^2.15.0` (**29 tests across 6 suites in `src/tests/`**) |

### 🔄 End-to-End Operational Lifecycle Workflow:

```mermaid
flowchart LR
    Intake["1. Inspection Intake"] --> Offline["2. Offline Checklist & 6-MB Chunk Queue"]
    Offline --> Sync["3. CloudSync / Yjs Convergence"]
    Sync --> SignOff["4. Conflict Resolution & Dual Signatures"]
```

### ⚡ Local Development & Verification:

```bash
# 1. Clone and install dependencies
git clone https://github.com/Tharun4743/FieldSync.git
cd FieldSync
npm install

# 2. Start local Vite development server (http://localhost:5173)
# Or launch via Windows helper: run.bat
npm run dev

# 3. Verify Automated Linter & Production Build
npm run lint      # Runs oxlint
npm run build     # Runs tsc -b && vite build
```

---

## 5. 📈 Quantifiable Impact & Measurable Benefits

- **Verified Automated Quality Coverage**: Ships **29 unit and integration tests across 6 suites** (`billingFlow`, `customerWorkflow`, `enterpriseFeatures`, `localDatabase`, `offlineProductivity`, `syncAndMigration`) backed by `fake-indexeddb` and `msw`.
- **12 Unified Field Workflows**: Consolidates checklists, measurements, before/after evidence, digital signatures, invoicing/UPI QR, asset history, SLA countdowns, voice notes, photos, and audit trails in one offline UI.
- **6-Language Accessibility Out-of-the-Box**: Serves regional industrial technicians natively in English, Tamil, Hindi, Telugu, Kannada, and Malayalam alongside offline speech read-aloud.
- **Resilient Bandwidth Utilization**: Prioritizes lightweight voice telemetry while streaming media blobs in resumable **6 MB** byte ranges.

---

## 6. 🚀 Feasibility, Operational Viability & Scalability

- **Vercel Edge + Serverless Deployment**: Configured via [`vercel.json`](vercel.json) with `30s` serverless function timeouts and immutable `Service-Worker-Allowed: /` headers for `/sw.js`.
- **Resilient Sync Fallback**: `src/lib/sync/cloudSync.ts` coordinates batched delta pushes/pulls cleanly with `/api/sync/push`, `/api/sync/pull`, and offline IndexedDB queues.
- **RBAC Security Boundaries**: Restricts `/admin` views via `RequireRole` and supervisor conflict overrides backed by Supabase PostgreSQL RLS policies.

---

## 7. 👨‍💻 Engineering Author

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🔍 <b>FINDORA AI</b> — 6-Signal Campus Lost &amp; Found Intelligence Network &amp; Telegram Bot &nbsp;<a href="https://github.com/Tharun4743/findora-ai"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://findoravsbec.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🧠 <b>TK-Vault (AURA)</b> — Sovereign Document Intelligence &amp; Air-Gapped Local RAG Engine &nbsp;<a href="https://github.com/Tharun4743/TK-Vault"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a><br/>
        • 🛡️ <b>SecureMailScope</b> — AI-Assisted Cryptographic Email Security Posture Engine &amp; MV3 Extension &nbsp;<a href="https://github.com/Tharun4743/SecureMailScope"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>
      </p>
      <p>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## 8. 🔒 License

Governed by the [Proprietary License](LICENSE.md) (*Copyright © 2024–2026 Tharunkumar K — All Rights Reserved*). Upstream collaborator mirror: [`mailanupuda/fieldsync`](https://github.com/mailanupuda/fieldsync).

<!-- =========================================================================
   SEO & RECRUITER METADATA
   Project: FieldSync — Offline-First Collaborative Field Inspection PWA
   Canonical URL: https://github.com/Tharun4743/FieldSync
   Author: Tharunkumar K (Tharun4743)
========================================================================= -->
