# PROJECT DOCUMENTATION

## Project Information

* **Project Name**: PPC Project Milestone Tracker
* **Project Code/ID**: TAPPC-160526-ASN-005
* **Version**: 1.0.0
* **Mode**: Standalone Frontend Application

---

## Project Overview

A standalone client-side web application developed for **Technoshell Automations Pvt Ltd** to track project timelines, metadata, and milestone schedules across departments (Sales, Design, Purchase, Production, Assembly, etc.). The system enables project managers and coordinators to record plan-vs-actual start and end dates, compute project delay offsets automatically, view visual Gantt charts, and export reports in Excel and PDF formats.

---

## Problem Statement

Before the implementation of this system, project milestone tracking at Technoshell Automations relied on manual spreadsheets, creating several key inefficiencies:
- **Manual Calculations**: Durations, required days, actual days, and delays had to be calculated manually, causing human error and slow response cycles.
- **Lack of Real-Time Visualization**: Creating Gantt charts to track plan vs. actual dates was labor-intensive and did not update automatically when milestone dates changed.
- **Inefficient Reporting**: Exporting standardized customer checklists and reports for management reviews took hours of manual formatting.

---

## Solution Provided

The PPC Project Milestone Tracker solves these operational issues by providing:
- **Local Browser Storage**: Uses client-side `localStorage` (`ppc_projects`) for instant page rendering and persistent local saves with zero external infrastructure.
- **Automated Analytics Engine**: Real-time KPI blocks automatically compute Required Days, Actual Days, and Delay Days at both individual milestone and overall project levels.
- **Interactive Gantt Charts**: A visual timeline dynamically mapping Plan vs. Actual bars with color-coded legends tailored to each department and adjustable zoom intervals (Daily, Weekly, Monthly).
- **One-Click Exports**: On-the-fly client-side generation of styled Excel spreadsheets and landscape A3/A4 PDFs matching Technoshell's layout guidelines.

---

## Target Users

* **Managers (PPC & Project Owners)**: Create new projects, update PO dates, audit overall schedules, and generate analytical exports.
* **Operators (Department Leads)**: Input and modify Committed and Actual dates for their respective milestones.
* **Clients & Stakeholders**: Review project statuses, view timelines, and download milestone reports.

---

## Technologies Used

### Frontend

* **Technology**: HTML5, Vanilla JavaScript (ES6+), CSS3 (HSL palettes, responsive layouts, glassmorphism UI, light/dark styling)
* **Libraries**: Tabler Icons, ExcelJS, FileSaver, and html2pdf.js

### Storage & Processing

* **Storage**: Browser `localStorage` (`ppc_projects`)
* **Calculations**: Deterministic client-side scheduler calculations for durations, delays, OTD%, and deadline summaries
* **Export Engine**: Client-side workbook and PDF rendering via ExcelJS and html2pdf.js

---

## System Architecture

### Technical Architecture Diagram

The system operates as a standalone client-side web application (`public/index.html` and `public/gantt.html`).

```mermaid
graph TD
    subgraph Client Browser
        UI[Vanilla HTML5/CSS3/JS UI]
        StateManager[Project & Milestone State Manager]
        LocalCache[(Browser localStorage: ppc_projects)]
        ExportEngines[Export Engines: ExcelJS & html2pdf]
    end

    UI <--> |Read/Write Project State| StateManager
    StateManager <--> |JSON Stringify/Parse| LocalCache
    UI --> |Export Requests| ExportEngines
    ExportEngines --> |Downloads File| UserDownload[User Filesystem]
```

### Departmental Milestone Sequence Flow

The tracker manages project steps linearly through **18 operational milestones** spanning different departments:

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

    subgraph 2. Procurement & Preparation Phase
        D2 --> E1[Electrical-B/T: BOM Release]
        E1 --> K1[Kitting Store: BOM Handover]
        K1 --> P1[Purchase: 100% Boughtout Parts]
        P1 --> PP1[PPC: Manufacturing BOM Release]
        PP1 --> P2[Purchase: 100% Raw Materials]
    end

    subgraph 3. Production & Mechanical Kitting Phase
        P2 --> PP2[PPC: Machine parts to Kitting]
        PP2 --> PP3[PPC: Tooling parts to Kitting]
        PP3 --> PR1[Production: Machine parts mfg done]
        PR1 --> PR2[Production: Tooling parts mfg done]
        PR2 --> DS1[Dies & Blocks: Rollers/Cliché to Kitting]
        DS1 --> K2[Kitting Store: Machine/Parts to Assembly]
    end

    subgraph 4. Assembly & Software Testing Phase
        K2 --> E2[Electrical: Drawings to Assembly]
        E2 --> A1[Assembly: Machine Assembly]
        A1 --> A2[Assembly: Tooling Assembly]
        A2 --> ES1[Electrical & Software: Start Up]
        ES1 --> SW1[Software: 100% Completion]
    end

    subgraph 5. Validation & Acceptance Phase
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

## Export & Local Storage Flows

### Client Data Save Flow

```mermaid
sequenceDiagram
    autonumber
    actor Operator as Department Lead
    participant Frontend as Browser Client (HTML/JS)
    participant LocalCache as Browser localStorage

    Operator->>Frontend: Enter Committed/Actual date in input cell
    Frontend->>Frontend: Update local state & calculations in memory
    Frontend->>LocalCache: Save serialized JSON projects array
    Frontend->>Frontend: Re-render checklist & Gantt view immediately
```

### PDF & Excel Export Flows

Reports are generated directly in the browser:

```mermaid
graph TD
    %% Excel export
    UserExcel[Request Excel Export] --> InitWorkbook[ExcelJS: Create Workbook]
    InitWorkbook --> AddChecklist[Add Checklist Worksheet]
    AddChecklist --> ApplyBorders[Apply Grid Borders & Fonts]
    ApplyBorders --> StyleHeader[Apply Header Colors]
    StyleHeader --> FillData[Populate Milestone Rows]
    FillData --> CalculateFormula[Inject Totals & Delay Differences]
    CalculateFormula --> SaveExcel[FileSaver: Download .xlsx File]

    %% PDF export
    UserPDF[Request PDF Export] --> CloneView[Clone Milestone Checklist HTML Element]
    CloneView --> PrepPage[Remove Interactive Inputs & Buttons]
    PrepPage --> InjectTexts[Replace Inputs with Text Values]
    InjectTexts --> Html2Pdf[html2pdf: Convert Layout to Canvas]
    Html2Pdf --> CreatePDF[jsPDF: Build Landscape Document]
    CreatePDF --> SavePDF[Download A3/A4 Landscape PDF]
```

---

## Layout References

### 1. Dashboard Interface (`public/index.html`)
Displays project KPI metric summaries (Required Days, Actual Days, Delays), active project tabs navigation, search box, "New Project" dialog, Deadline Summary dashboard, and the milestone checklist with editable date cells.

### 2. Standalone Timeline (`public/gantt.html`)
Displays Plan and Actual Gantt bars horizontally, color codes mapped per department, month headers, weekend markers, and duration tooltips. Accessible via `gantt.html?id=<project_id>` or the Fullscreen Gantt button on the project card.
