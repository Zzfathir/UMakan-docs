# UMakan — campus food rescue (WIX2002 Project Management, Universiti Malaya)

UMakan lets approved organisers (clubs, faculty offices, campus outlets) post surplus food after events. UM students reserve one portion, collect it with a QR code, and the sustainability office sees how much food was rescued for SDG 2 / SDG 12 reporting.

**Live app:** https://umakan-production.weweb.io/

The app is built in **WeWeb** (low-code) with the **WeWeb backend** (PostgreSQL database, WeWeb Auth with email + Google sign-in, storage). The app itself lives in the WeWeb project; WeWeb's code export to GitHub needs a paid plan, so this repository holds the project's documentation, build reference and screenshots.

## What's in this repo

| Path | What it is |
|---|---|
| [docs/umakan-app-flow-and-test-guide.md](docs/umakan-app-flow-and-test-guide.md) | How the app works for each role (student, organiser, admin), the full test checklist, how to open it on a phone, Google sign-in setup |
| [docs/weweb-build-reference.md](docs/weweb-build-reference.md) | Technical build reference: tables, backend endpoints, table views, pages, workflows, design decisions, test results and fixes |
| [docs/image-credits.md](docs/image-credits.md) | Sources and licences of the food photos (Wikimedia Commons) |
| [docs/screenshots/](docs/screenshots/) | Build and test screenshots in order (00–67), for the report and vlog |
| [assets/](assets/) | UMakan logo (bread mascot) |

## Key features

- **Browse first:** anyone can see live food; sign-in is asked only when reserving.
- **Students (@siswa.um.edu.my only)** reserve 1 portion per listing. One database statement handles the last portion, so it can never go to two people. A QR code and a UMK-xxxx code are used for pickup. Students can cancel.
- **Organisers (any email, approved by an admin)** post listings with a food-safety checklist and an optional photo, scan or type pickup codes, close listings with portions left and weighed kg, and see their impact.
- **Admin (sustainability office)** sees campus impact by week, month or semester, exports CSV for SDG/QS reporting, removes unsafe listings with a reason, and approves or declines organiser applications.
- **Sign-in rules enforced on the server:** public sign-up is siswamail only, vendors apply first, and Google sign-ins that don't qualify are removed straight away.

## Accounts

Test accounts and their password are shared privately within the team. They are not stored in this repository.
