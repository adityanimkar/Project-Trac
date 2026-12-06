# PPC Project Milestone Tracker

> [!NOTE]
> For system architecture diagrams, client storage flow, and department pipeline flowcharts, refer to [PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md) and [DOCUMENTATION.md](DOCUMENTATION.md).

A standalone frontend project planning and tracking application designed for **Technoshell Automations**. This system allows project managers to track committed vs. actual timelines for multiple projects across departments, compute delays dynamically, visualize schedules on an interactive Gantt chart, and export checklists and timelines to Excel and PDF formats.

---

## Overview

The **PPC Project Milestone Tracker** runs entirely in the browser as a static HTML/CSS/JavaScript application. All project records and milestone schedules are stored locally in the browser using `localStorage` (`ppc_projects`), providing instant page rendering and immediate feedback during inline edits with no backend or database required.

---

## Tech Stack

- **HTML5 & CSS3**: Responsive layouts, light/dark styling, custom HSL palettes, and *Outfit* / *Inter* typography.
- **Vanilla JavaScript (ES6+)**: Client-side state management, KPI/delay calculations, search, deadline summaries, and `localStorage` persistence.
- **Tabler Icons**: UI icon set.
- **ExcelJS & FileSaver**: Client-side generation and download of formatted Microsoft Excel spreadsheets.
- **html2pdf.js**: Client-side generation of paginated landscape PDF documents (A3 and A4).

---

## Project Structure

```
Project-Tracker-PPC-TAPL-main/
│
├── .gitignore             # Git ignore rules
├── package.json           # Project metadata and static server script
├── README.md              # Project overview and usage guide
├── DOCUMENTATION.md       # Technical documentation
├── PROJECT_DOCUMENTATION.md # Detailed architecture and workflow diagrams
│
└── public/                # Standalone frontend application
    ├── index.html         # Main dashboard (checklists, inline editing, KPIs, exports)
    ├── gantt.html         # Standalone fullscreen zoomable Gantt chart timeline
    └── logo.png           # Corporate logo image
```

---

## Department Flow & Milestones List

The tracker manages milestones chronologically across **18 steps** grouped under respective departments:

1. **Sales**
   - `Sr. 1`: Machine 1st Kick off meeting
   - `Sr. 2`: Machine 2nd Kick off meeting
   - `Sr. 3`: Tooling Kick off meeting
2. **Design**
   - `Sr. 1`: Machine drawings & BOM release
   - `Sr. 2`: Tooling drawings & BOM release
3. **Electrical-B/T BOM**
   - `Sr. 1`: Electrical B/T BOM Released to Purchase
4. **Kitting Store**
   - `Sr. 1`: Machine drawings & BOMs handover to PPC
5. **Purchase-B/T Materials**
   - `Sr. 1`: 100% Boughtout parts ready for handover
6. **PPC**
   - `Sr. 1`: Manufacturing BOM H/o to Purchase
7. **Purchase- raw material**
   - `Sr. 1`: 100% raw materials
8. **PPC**
   - `Sr. 1`: 100% Machine Parts handover to Kitting Store
   - `Sr. 2`: 100% Tooling parts handover to kitting Store
9. **Production**
   - `Sr. 1`: 100% parts mfg done for Machine
   - `Sr. 2`: 100% parts mfg done for Tooling
10. **Dies & Blocks**
    - `Sr. 1`: Stamping cliché/ Sleeve / Rollers handover to Kitting
11. **Kitting Store**
    - `Sr. 1`: 100% machine with B/t Handover to Assembly
12. **Electrical- drawings**
    - `Sr. 1`: Electrical circuit drawings handover to assembly
13. **Assembly**
    - `Sr. 1`: Assembly of Machine
    - `Sr. 2`: Assembly of Tooling
14. **Electrical & Software**
    - `Sr. 1`: Machine Start Up
15. **Software**
    - `Sr. 1`: Machine 100% Software Work Completion
16. **T&T**
    - `Sr. 1`: Machine Validation
    - `Sr. 2`: Machine Tooling validation
17. **I-FAT**
    - `Sr. 1`: I-FAT (Internal Factory Acceptance Test)
18. **C-FAT**
    - `Sr. 1`: C-FAT (Customer Factory Acceptance Test)

---

## Primary Features

### 1. Interactive Milestone Checklist
- Tabular checklist mirroring Technoshell's physical schedule sheet.
- Inline date editing: click any date cell to pick or clear dates; changes persist immediately in `localStorage`.
- Flags milestones with delays greater than 5 days using visual highlights.

### 2. Real-Time Delay Analytics
Automatically calculates and updates KPIs at the top of each project view:
- **Required Days (Total)**: Aggregate committed days across all milestones.
- **Actual Days (Total)**: Aggregate actual days spent.
- **Total Delay Days**: Sum of `Actual - Required` days across milestones.
- **Project Req. Days (PO)**: Duration between Project PO Start and PO End.
- **Project Delay (PO vs Actual)**: Difference between PO schedule and actual completion.

### 3. Fullscreen Interactive Gantt Chart
- Dynamic timeline (`public/gantt.html`) displaying horizontal Plan vs. Actual bars.
- Department-specific color coding with Daily, Weekly, and Monthly zoom scales.
- Hover tooltips showing milestone dates, durations, and department labels.

### 4. Search & Deadline Summary
- Header search across project names, KOM numbers, IO numbers, and project owners.
- Dedicated Deadline Summary dashboard with date-range and department filtering.

### 5. Excel & PDF Exports
- **Checklist Export**: Styled Excel (`.xlsx`) workbook and landscape A3/A4 PDF report.
- **Gantt Chart Export**: Merged-cell Excel timeline and landscape PDF export.

---

## Running Locally

Because the app is completely frontend-only with no backend or database dependencies, you can run it in either of two ways:

1. **Open directly in a browser**:
   Open `public/index.html` in any modern web browser.

2. **Serve via a local static web server**:
   ```bash
   npm start
   ```
   *(Or use any static file server pointed at the `public/` directory, such as `npx serve public`.)*
