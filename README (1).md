# HerCare ❤️

HerCare is a daily health routine app for **Jabeen**. She follows a schedule of meals and water, marks each task as done, and a caregiver can check her progress from another phone.

The app is a single HTML file (`hercare-v3.html`). It works in any modern phone browser and can be added to the home screen.

---

## Features

**For Jabeen**
- **Home:** progress ring, completion message, water total, next task, and today's task list.
- **Routine:** meals with suggested foods, scheduled amounts, and completion buttons.
- **Water:** animated glass, water schedule, quick-add buttons (+100 ml, +250 ml), custom amounts, and extra entries.
- **Task actions:** Mark as Completed (or "I Drank Water"), Partly done (enter the amount taken), Skip, and Undo.

**For the caregiver**
- **Progress:** read-only view of Jabeen's day. Pick a date, filter by status or type, and see completion times and the amount left for partly done tasks.

**For the admin (protected by a PIN)**
- **Admin dashboard:** average completion, days recorded, average water, and today's percentage.
- **Needs attention:** lists tasks still pending after their scheduled time.
- **Daily completion:** progress bars for the last 7 or 30 days.
- **Task monitoring:** how often each task was completed, with status badges.
- **Routine editor:** change names, times (for example 7:30 PM), types, amounts, and units. Add or remove tasks, or reset to the default schedule.

---

## Daily schedule (default)

| Time | Item | Suggested food / amount |
|---|---|---|
| 7:00 AM | Early Morning | 1 glass of water |
| 7:00 AM | Water 1 | 250 ml |
| 8:00 AM | Breakfast | Idli, dosa, eggs or oats |
| 9:00 AM | Water 2 | 250 ml |
| 10:30 AM | Morning Snack | Fruits or nuts |
| 11:00 AM | Water 3 | 250 ml |
| 1:00 PM | Lunch | Rice, vegetables, dal and curd |
| 1:00 PM | Water 4 | 250 ml |
| 3:00 PM | Water 5 | 250 ml |
| 4:00 PM | Evening Snack | Sundal or fruit |
| 5:00 PM | Water 6 | 250 ml |
| 7:00 PM | Water 7 | 250 ml |
| 7:30 PM | Dinner | Chapati, dosa or light meal |
| 9:00 PM | Water 8 | 200 ml |
| 9:00 PM | Before Bed | Light snack if hungry |

**Daily water goal:** 1,950 ml (calculated from the water entries).

This is a sample schedule. Water needs vary depending on health, climate, activity and medical advice.

---

## How to use

### Jabeen's phone (owner)
1. Open the HerCare link.
2. Tap **Mark as Completed** (or **I Drank Water**) when a task is done.
3. Use **Partly done** to record a smaller amount, or **Skip** if a task is missed.
4. Use **Undo** if a tap was a mistake. The earlier entry is kept in history.

### Caregiver's phone (viewer)
1. Jabeen shares the link with the caregiver's Claude account as **Viewer**.
2. Open the link and sign in.
3. Open **Progress** to see Jabeen's tasks for today, or pick another date.
4. Open **Profile → Open admin dashboard** to see trends (after setting up the admin PIN on this phone).

The caregiver's phone is read-only. Taps that try to change data show "Only Jabeen's phone can save changes."

### Admin PIN
- The first time you open the admin dashboard on a phone, you create a PIN (at least 4 digits).
- After that, enter the PIN to open the dashboard. Tap **Lock** to hide it again.
- The PIN is stored only on that phone. It is not shared.
- This is a convenience lock, not real security. Anyone with access to the phone can reset it.

---

## Data and sync

- **Shared record:** the app stores Jabeen's routine and daily records in one shared document (`hercare/state`) using Claude's `db` capability. Any viewer with access sees changes live.
- **Local copy:** each phone also keeps a copy in its browser storage, so the app still opens without a connection.
- **History:** the shared record keeps the last **120 days**. Older days are removed from the shared copy.
- **Conflicts:** writes are last-writer-wins. Since Jabeen is the only editor, this should not cause problems in normal use.
- **Admin PIN:** stored per device and never shared.

---

## Limits (current version)

- **Privacy:** anyone the owner shares the link with can read Jabeen's data. This is not a substitute for real authentication or health-data protections.
- **Permissions:** access depends on how the link is shared, not on individual login accounts.
- **No file export yet:** published pages cannot download files. CSV export will come with the Firebase version.
- **No push reminders yet:** notifications need the Firebase Cloud Messaging setup.
- **Not yet tested on a real two-phone setup.** Please verify before relying on it.

---

## Files in this project

| File | Purpose |
|---|---|
| `hercare-v3.html` | **Current app.** Complete single-file version: design, schedule, admin, and sharing. |
| `hercare-v2.html` | Earlier version (light theme, no purple redesign). Kept for reference. |
| `hercare.html` | First version. Kept for reference. |
| `README.md` | This document. |

Use `hercare-v3.html` for everyday use.

---

## Browser support

Works on current versions of Chrome, Safari, Edge and Firefox on Android and iPhone. Layout adapts for small phones and wider screens (the sidebar appears at 960 px and wider).

Reduced-motion settings are respected. Animations stop if the phone's accessibility setting asks for less motion.

---

## Roadmap

1. **Firebase version:** real sign-in for Jabeen and each caregiver, per-person permissions, and Firestore storage (see the original technical spec).
2. **Notifications:** push reminders for meals and water (Firebase Cloud Messaging).
3. **Export:** CSV or PDF reports for the caregiver.
4. **Profile:** Jabeen's name and photo, editable from the app.
5. **Caring messages:** caregiver notes shown on Jabeen's Home screen.
6. **Real food and water artwork:** replace the emoji placeholders with 3D illustrations.

---

## Credits

Design: purple glass theme with Poppins and Inter fonts. Built as a single HTML file with plain JavaScript and CSS (no frameworks or build step).
