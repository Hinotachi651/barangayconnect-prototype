# BarangayConnect: A Web-Based Barangay Resident Services Portal (UI Prototype)

**Group 3**
**Members:** Mamao, Estorco, Encisa, Amarille, Soriano
**Section:** BSIT-3A

A clickable UI prototype for residents only. It has no backend or database. All data is fictional and nothing is saved.

## How to open
1. Download or clone this repository.
2. Double-click `index.html` (use Chrome or Edge). No install needed. An internet connection is optional and only loads a font.
3. Click **Sign in** on the first screen (demo login, no real authentication).

## Main user flow (Barangay Clearance request)
Sign in → **Home** → **Request a document** → fill in form → **Review** → **Submit request** → **Confirmation** (reference number) → **Track this request** → **Status** timeline → click **Simulate next status (demo)** to move it to *Ready for pickup*.

## Requirement-to-screen checklist
> Replace or edit these rows so they match the functional requirements in your actual proposal.

| # | Functional requirement | Screen / section in the prototype |
|---|---|---|
| FR1 | Resident can register an account and submit proof of residency | **Create an account** screen |
| FR2 | Resident can sign in | **Sign in** screen |
| FR3 | Resident can see services and updates at a glance | **Home** (service tiles, latest announcement) |
| FR4 | Resident can request a Barangay Clearance | **Request a document** form → Review → Confirmation |
| FR5 | Resident can request other certificates (Residency, Indigency) | Same form, **Document type** dropdown |
| FR6 | Resident can see fees and choose a release option before submitting | **Review** screen (fee row) and **Release option** field |
| FR7 | Resident can track the status of requests | **My requests** table and **Status** timeline |
| FR8 | Resident can cancel a pending request | **Status** screen, **Cancel request** button and confirmation dialog |
| FR9 | Resident can report a community concern | **Report a concern** form and recent reports table |
| FR10 | Resident can read announcements and events | **Announcements** screen (with reminder button) |
| FR11 | Resident gets notifications | **Notifications** button in the header (dialog) |
| FR12 | Resident can view officials, office hours and hotlines | **Directory** screen |
| FR13 | Resident can update profile and household members | **My profile** screen |

## Screenshots to capture for the PDF (in order)
1. Sign in
2. Create an account
3. Home
4. Request a document (form)
5. Review your request
6. Request submitted (confirmation)
7. Status (timeline at *Submitted*)
8. Status after clicking *Simulate next status* (e.g. *Ready for pickup*)
9. My requests (table)
10. Cancel request dialog
11. Report a concern
12. Announcements
13. Notifications dialog
14. Directory
15. My profile

## Files
- `index.html`: the whole prototype (HTML, CSS, JavaScript in one file)
- `README.md`: this file
