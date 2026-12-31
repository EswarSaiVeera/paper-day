# My Tracker — personal day planner (standalone build)

Open `paper-day.html` by double-clicking it. It needs no server, no install and no internet connection. Your data is saved in the browser's localStorage. Sign in with Google in **Settings** to sync it between devices, or use **Export** there to keep a backup.

## Install on your phone (works offline)
Upload the whole `paper-day-app/` folder to any HTTPS host, for example Netlify Drop (app.netlify.com/drop) or GitHub Pages. Open the link on your phone and choose **Add to Home Screen** (Safari: Share menu; Chrome: ⋮ menu). After the first visit the app works with no connection.

- `sw.js` caches the app. When you change `index.html`, increase `VERSION` in `sw.js` so phones download the update; they get it the next time the app is reopened.
- `index.html` is a copy of `paper-day.html`. Copy it again after editing the standalone file.

## Shortcuts
- `N`: Quick Add (understands plain language, for example "Pay electricity bill tomorrow ₹1850", "Walk for 30 minutes at 6 PM", "Spent ₹250 on lunch", "Buy milk")
- `Ctrl/⌘ + K`: command bar (search pages, tasks, events, bills, notes, journal entries, goals and actions)
- `Esc`: close a dialog

## Pages
Today · Calendar · Plans · Health · Money · Shopping · Family · Journal. On phones, the bottom bar shows Today, up to three pages you choose, and **More**. On wider screens, a sidebar shows all eight. Any page except Today and Calendar can be hidden in Settings.

## Architecture (inside the single file)
| Layer | Where | Notes |
|---|---|---|
| Utilities | `utilities` section | Local-date helpers (dates are `YYYY-MM-DD` strings in local time) and ₹ formatting |
| Data model + seed | `seed()` | One state object `S`. The demo data is built relative to today's date |
| Storage | `load/save/commit` | localStorage key `paperday.v1`, with a shape check and import/export |
| Derived data | `derived data` section | Habit auto-completion, streaks, goal %, needs-attention list and spending are **computed** from the state, never copied |
| Cloud sync | `syncStart`, `merge3` | Optional Google sign-in (Firebase). Changes from two devices are merged entry by entry |
| Business logic | `setBillPaid`, `shopPrice`, `parseQuick` | Rules that touch more than one page |
| CRUD | `ED` registry + `openEditor` | One generic form handles add, edit, delete and validation for every entry type |
| UI | `pg*` functions | Each page is a pure function of `S` that returns markup. `render()` redraws after every change |
| Interaction | `A` (click actions), `F` (inline forms), `draggable()` | Event delegation. Drag uses pointer events, so it works with touch and mouse |

## How the pages update each other
- Adding a meal in Health adds its ingredients to the Shopping list.
- Marking a bill paid records an expense in Money, removes the pending flag in Calendar and Needs attention, and creates next month's bill if it repeats.
- Steps drive the Today card. Workouts and completed health tasks tick Exercise.
- Expenses update Today's budget, Money's charts and the weekly review.
- A mood set on Today, in Close the day or in the Journal is the same record. It feeds the weekly chart and the year-in-pixels view.
- Calendar events appear on the Today timeline. Dragging a block on either view reschedules the same item.
- Money → Savings holds a 100-box challenge for each year (₹20 to ₹2,000, ₹1,01,000 in all) next to the savings jars. Boxes are kept apart from expenses.
- A savings jar that a goal is linked to drives that goal's progress.

## Known limits
- Reminders use the browser Notification API and fire only while the page is open. Background push would need a service worker and a server.
- Family portraits are drawn illustrations by default, because real photos can't ship inside an offline file. You can add a real photo with the photo field in each edit form; it is resized and stored on this device.
