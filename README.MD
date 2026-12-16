# Recall Efficiency Tracker

A Google Apps Script application for Google Sheets that automates the ingestion, deduplication, and cross-referencing of **Recall** outreach data and **athenaOne** scheduling data to measure Annual Physical booking efficiency and generate executive PDF reports.

---

## Features

* **Automated CSV Ingestion & Detection:** Scans a designated Google Drive Inbox folder, automatically distinguishes between Recall and athenaOne CSV exports based on headers, and moves processed files to a `Processed/` subfolder with standardized naming.
* **Smart Deduplication (Upsert):**
  * **Recall (`DB_Recall`):** Deduplicates by `Chart # | Reminder 1`, preserving existing values while updating newly sent Reminders 2/3 and status changes.
  * **athenaOne (`DB_Athena`):** Deduplicates by `Patient Chart ID | Appointment Date | Schedule Date | Appointment Type`. Collapses same-day cancel/rebook duplicates by prioritizing active appointment statuses over cancelled ones.
* **Cohort-Based Efficiency Analytics:** Filters by `Reminder 1` date range (or Global history), excludes patients who already had an active appointment booked prior to Reminder 1 (`Pre-Recall`), and calculates net conversion rate, cancellation-only rate, and average response time.
* **Attribution & Audit:** Breaks down bookings by reminder touchpoint (`Reminder 1`, `2`, `3`), booking channel (`API / Portal` vs. `Staff`), and office, while flagging sync discrepancies between Recall and athenaOne.
* **Executive PDF Export:** Generates a formatted PDF report and saves it directly to a `PDF_Reports/` subfolder in Google Drive.

---

## Repository Structure

```text
.
├── Code.gs       # Google Apps Script backend (ingestion, upsert, analytics, PDF generation)
├── Sidebar.html  # Control panel UI for Google Sheets
└── README.md     # Project documentation
```

---

## Setup & Installation

1. Create a new **Google Sheet** to serve as the database (`DB_Recall`, `DB_Athena`, and `Process_Log` tabs are created automatically).
2. Create a **Google Drive folder** to act as the CSV Inbox and copy its Folder ID from the URL.
3. In Google Sheets, go to **Extensions → Apps Script**.
4. Create/replace the files with `Code.gs` and `Sidebar.html` from this repository.
5. In `Code.gs`, update `CONFIG.INBOX_FOLDER_ID` with your Google Drive folder ID:
   ```javascript
   const CONFIG = {
     INBOX_FOLDER_ID: 'YOUR_DRIVE_FOLDER_ID_HERE',
     PROCESSED_SUBFOLDER: 'Processed',
     PDF_SUBFOLDER: 'PDF_Reports',
     ...
   };
   ```
6. Save the project, reload the Google Sheet, and authorize the script when prompted.
7. Access the tool from the custom menu: **📊 Recall Efficiency → Open Control Panel**.

---

## Required CSV Exports

### 1. Recall KPI Export
* **Required Headers:** `Chart #`, `Patient name`, `Office`, `Last physical`, `Reminder 1`, `Reminder 2`, `Reminder 3`, `Status`, `Appointment date`, `Rendering provider`, `Booked via`.

### 2. athenaOne Physicals Export
* **Required Headers:** `Patient chart Id`, `patientid`, `patient name`, `apptdate`, `apptslotstatus`, `apptscheduledate`, `appt schdlng prvdr`, `appttype`, `apptscheduledby`.
* **Important Filter:** Always filter athenaOne exports by **`Appointment Schedule Date` (`apptscheduledate`)**, **not** `Appointment Date`. Filtering by `Appointment Date` will miss patients who booked recently for future appointments.

---

## Standard Operating Procedure (Bi-Weekly Workflow)

To ensure accurate conversion metrics, reports follow a **15-day maturation rule** (allowing patients to complete the full 3-reminder sequence before evaluating efficiency) and a **45-day rolling upload** (keeping prior statuses and cancellations up to date without creating duplicates).

| Run Date | Recall & athenaOne Export Range | PDF Report Range (`Reminder 1`) | Deliverable |
| :--- | :--- | :--- | :--- |
| **1st of the Month** | Last 45 days up to today | **1st – 15th** of prior month | First-Half Check-In |
| **15th of the Month** | Last 45 days up to today | **1st – End** of prior month | Full Monthly Close |

### How to Run
1. Upload both `.csv` files (Recall and athenaOne) to the Google Drive **Inbox** folder.
2. Open the Google Sheet → **📊 Recall Efficiency → Open Control Panel**.
3. Click **Process New Files** to ingest, deduplicate, and archive the CSVs.
4. Enter the target `Reminder 1` date range (leave **Global Efficiency** unchecked for executive reports to avoid including unmatured contacts).
5. Click **View Summary** to preview metrics, then click **Export PDF to Drive**.

---

## Key Metric Definitions

* **Eligible Base:** Total contacted patients minus **Pre-Booked** patients (those who already had an active future appointment scheduled before `Reminder 1`).
* **Booking Efficiency:** Percentage of the Eligible Base with at least one active appointment scheduled on or after `Reminder 1`.
* **Cancelled Only:** Patients who scheduled after `Reminder 1` but subsequently cancelled with no active replacement appointment.
* **Avg. Response Time:** Average days between `Reminder 1` and the first active `Schedule Date` (capped at 180 days).
* **Recall vs. athenaOne Audit:**
  * *Reminded only but booked:* Marked `Reminded only` in Recall, but has an active appointment in athenaOne.
  * *Patient told us (not in athenaOne):* Marked `Scheduled (patient told us)` in Recall, with no matching appointment found in athenaOne.
