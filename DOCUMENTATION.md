# Project Milestone Tracker - Technical Documentation

---

## 1.1 Project Overview
The **PPC Project Milestone Tracker** is a standalone browser-based application developed for the **Production Planning & Control (PPC)** division of **Technoshell Automations Pvt Ltd**. The system acts as a scheduler and auditing tool, monitoring the progress of machine manufacturing and tooling assignments across 18 distinct milestones spanning corporate departments.

By integrating real-time inline tracking sheets, live Gantt chart visualizers, and customized Excel/PDF export mechanisms, the system provides project leads and stakeholders with instant operational feedback, delay diagnostics, and standardized reporting capability directly in the browser.

---

## 1.2 Problem Statement (Challenges Faced by Users)
Prior to this tracker, planning and milestone verification relied heavily on static spreadsheets managed individually within various departments. This method introduced several inefficiencies:
- **Labor-Intensive Math**: Milestone durations, required days, actual days, and project-wide scheduling delays were hand-calculated, introducing calculation errors and slow progress audits.
- **Lack of Real-Time Visualization**: Generating Gantt timeline charts to track committed versus actual schedules was a manual process that quickly fell out of sync when actual milestone dates shifted.
- **Sluggish Handover & Reporting**: Producing standardized checklists and reports for customer reviews or internal meetings consumed hours of manual formatting.

---

## 1.3 Solution Provided
The system addresses these inefficiencies with a self-contained client-side web application:
- **Zero-Lag Local Persistence**: All project and milestone updates are saved directly to browser `localStorage` (`ppc_projects`) for immediate feedback with no external server dependency.
- **Real-Time KPI Analytics**: The UI dynamically calculates cumulative metrics, highlighting delayed tasks immediately.
- **Dynamic Vector Gantt Timeline**: An interactive timeline color-coded by department that adjusts calendar grids dynamically to fit daily, weekly, or monthly zoom scopes.
- **Automated Reports**: Standardized, corporate-aligned Excel worksheets and print-ready landscape PDFs generated client-side at the click of a button.

---

## 2. Target Users & Tech Stack

### Target User Matrix

| User Group | Responsibilities | Interface Mode |
| :--- | :--- | :--- |
| **PPC Managers** | Initialize new projects, establish baseline PO start/end dates, audit cumulative delays, and generate exports. | Full CRUD & Export Options |
| **Department Leads** | Enter and adjust committed and actual start/end dates for their respective milestones. | Inline Date Editing |
| **Executives / Clients** | Review overall project timelines, inspect Gantt charts, and export PDF schedules. | Read-Only & Export Options |

### Technologies Used

- **Frontend**:
  - Vanilla HTML5, CSS3, and ES6+ JavaScript (responsive light/dark styling, HSL color palettes, Outfit & Inter typography)
  - Helper libraries: `ExcelJS` & `FileSaver` (client-side spreadsheet construction), `html2pdf.js` (client-side A3/A4 landscape PDF generation), and `Tabler Icons`
- **Client Persistence**:
  - Browser `localStorage` (`ppc_projects` key) storing normalized project metadata and milestone maps as JSON.

---

## 3. Client Architecture & Data Flow

### 3.1 System Architecture Diagram

```mermaid
graph TD
    User[User / Project Lead] <--> UI[Browser UI: public/index.html & public/gantt.html]
    UI <--> State[In-Memory Projects State & KPI Engine]
    State <--> LocalCache[(Browser localStorage: ppc_projects)]
    UI --> Exports[ExcelJS / FileSaver / html2pdf.js]
    Exports --> Files[Downloaded .xlsx / .pdf Reports]
```

### 3.2 Client Data Model

Projects are stored in `localStorage` under the `ppc_projects` key as an array of objects:
- **Project fields**: `id`, `name`, `kom`, `owner`, `ps` (PO Start), `pe` (PO End), `as` (Actual Start), `ae` (Actual End), `status` (`active` / `completed`), `category` (`MM` / `T`), and `milestones`.
- **Milestone map**: Keyed as `${dept}__${sr}` with `{ cs, ce, as, ae }` date strings.

### 3.3 Local Update Flow

```mermaid
sequenceDiagram
    autonumber
    actor Operator as Department Lead
    participant Frontend as Browser Client (HTML/JS)
    participant LocalCache as Browser localStorage

    Operator->>Frontend: Edit committed/actual date cell
    Frontend->>Frontend: Recalculate milestone durations & delay metrics
    Frontend->>LocalCache: Save serialized projects JSON array
    Frontend->>Frontend: Refresh checklist & Gantt timeline immediately
```

---

## 4. Department Milestone Pipeline Flow

```mermaid
graph TD
    classDef sales fill:#ffe4e6,stroke:#f43f5e,stroke-width:2px;
    classDef design fill:#f5f3ff,stroke:#8b5cf6,stroke-width:2px;
    classDef elect fill:#ecfdf5,stroke:#10b981,stroke-width:2px;
    classDef store fill:#fef3c7,stroke:#d97706,stroke-width:2px;
    classDef purchase fill:#ccfbf1,stroke:#14b8a6,stroke-width:2px;
    classDef ppc fill:#e0e7ff,stroke:#6366f1,stroke-width:2px;
    classDef prod fill:#ffedd5,stroke:#f97316,stroke-width:2px;
    classDef dies fill:#fef3c7,stroke:#b45309,stroke-width:2px;
    classDef assembly fill:#fdf4ff,stroke:#d946ef,stroke-width:2px;
    classDef software fill:#f1f5f9,stroke:#64748b,stroke-width:2px;
    classDef validation fill:#f0f9ff,stroke:#0ea5e9,stroke-width:2px;

    subgraph 1. Sales & Design Phase
        S1[Sales: Machine 1st KOM] --> S2[Sales: Machine 2nd KOM]
        S2 --> S3[Sales: Tooling KOM]
        S3 --> D1[Design: Machine BOM Release]
        D1 --> D2[Design: Tooling BOM Release]
    end

    subgraph 2. Procurement Phase
        D2 --> E1[Electrical-B/T: BOM Release]
        E1 --> K1[Kitting Store: BOM Handover]
        K1 --> P1[Purchase: 100% Boughtout Parts]
        P1 --> PP1[PPC: Manufacturing BOM Release]
        PP1 --> P2[Purchase: 100% Raw Materials]
    end

    subgraph 3. Production & Kitting
        P2 --> PP2[PPC: Machine parts to Kitting]
        PP2 --> PP3[PPC: Tooling parts to Kitting]
        PP3 --> PR1[Production: Machine parts mfg done]
        PR1 --> PR2[Production: Tooling parts mfg done]
        PR2 --> DS1[Dies & Blocks: Rollers/Cliché to Kitting]
        DS1 --> K2[Kitting Store: Machine/Parts to Assembly]
    end

    subgraph 4. Assembly & Startup
        K2 --> E2[Electrical: Drawings to Assembly]
        E2 --> A1[Assembly: Machine Assembly]
        A1 --> A2[Assembly: Tooling Assembly]
        A2 --> ES1[Electrical & Software: Start Up]
        ES1 --> SW1[Software: 100% Completion]
    end

    subgraph 5. Validation & Acceptance
        SW1 --> V1[T&T: Machine Validation]
        V1 --> V2[T&T: Tooling Validation]
        V2 --> IF1[I-FAT: Internal Inspection]
        IF1 --> CF1[C-FAT: Customer Sign-off]
    end

    class S1,S2,S3 sales;
    class D1,D2 design;
    class E1,E2,ES1 elect;
    class K1,K2 store;
    class P1,P2 purchase;
    class PP1,PP2,PP3 ppc;
    class PR1,PR2 prod;
    class DS1 dies;
    class A1,A2 assembly;
    class SW1 software;
    class V1,V2,IF1,CF1 validation;
```

---

## 5. Interface Overview
- **Dashboard Interface (`public/index.html`)**: Tabular checklist view with project tabs, real-time KPI metrics (Required Days, Actual Days, Delays), search dropdowns, Deadline Summary dashboard, and interactive date inputs.
- **Interactive Timeline (`public/gantt.html`)**: Standalone fullscreen Gantt chart displaying Plan vs. Actual bars with custom HSL department color codes, interactive zoom settings (Daily, Weekly, Monthly), and hover tooltips.

---

## 6. Operational Notes
- **Local Browser Storage**: All modifications are stored in the browser's `localStorage` (`ppc_projects`). Clearing browser site data will clear stored projects unless exported to Excel/PDF.
- **Standalone Execution**: Open `public/index.html` directly in a browser or serve the `public/` folder with any static HTTP server.
