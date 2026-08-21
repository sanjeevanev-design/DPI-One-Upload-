# DPI One — Bus Route Upload Form

A front-end form for submitting **Dharmapuri local bus route** information — bus details, stops, timings, distances, and ticket prices — with live validation and a route preview.

> ⚠️ **Demo / prototype only.** This build uses an in-memory mock data layer (no Firebase, no backend, no API key). All submitted routes live only in the browser session and are lost on reload. See [Mock Data Layer](#mock-data-layer) below.

---

## ✨ Features

- **Bus details form** — bus number, bus type (Government/Private), start/end place & time
- **Dynamic bus stops** — add/remove stops, each with place, time, distance (km), and ticket price
- **Autocomplete** for place fields, backed by a mock place list
- **Live route preview** — trip duration, stop count, from/to summary, updates as you type
- **Overnight trip detection** — flags routes that cross midnight
- **Full client-side validation**:
  - Required fields, bus number format, duplicate place names
  - Stops must be in chronological order and within the trip's time window
  - Distance (km) must strictly increase stop-to-stop
  - Ticket price and distance bounds checking
- **Accessible by design** — `aria-invalid`, `aria-describedby`, labeled dynamic fields, keyboard-operable custom dropdown/autocomplete, live regions for stop add/remove and toast alerts
- **No dependencies to install** — single HTML file, Bootstrap Icons + Google Fonts via CDN

---

## 🗂 Project Structure

```
.
├── upload-route.html   # Entire app: markup, styles, and logic in one file
└── README.md
```

This is intentionally a **single-file, dependency-free** build — just open it in a browser, no build step required.

---

## 🚀 Getting Started

### Run locally

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
open upload-route.html      # macOS
# or
start upload-route.html     # Windows
# or just double-click the file / drag it into a browser
```

No `npm install`, no build tools — it's plain HTML/CSS/JS.

### Run with a local server (optional, recommended)

Some browsers restrict certain APIs (like `<input type="time">`'s `showPicker()`) under the `file://` protocol. If you hit issues, serve it locally:

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then visit `http://localhost:8000/upload-route.html`.

---

## 🧩 Mock Data Layer

This build ships **without a real backend**. Two functions simulate one:

| Function | Simulates | Notes |
|---|---|---|
| `mockGetPlaces()` | Fetching saved places | Reads from a static `MOCK_PLACES` array with a fake network delay |
| `mockAddRoute(routeData)` | Saving a submitted route | Pushes into an in-memory `mockRoutesStore` array and returns a fake ID |

**To connect a real backend** (e.g. Firebase/Firestore, or your own REST API), replace these two functions — the rest of the app (validation, form state, preview rendering) doesn't need to change.

```js
// Example: swapping in a real API call
async function mockAddRoute(routeData) {
  const res = await fetch("/api/routes", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(routeData)
  });
  const { id } = await res.json();
  return id;
}
```

---

## ✅ Validation Rules

| Field | Rule |
|---|---|
| Bus Number | Required, alphanumeric, 2–5 characters, must contain at least one digit |
| Bus Type | Required — Government or Private |
| Start / End Time | Required, must not resolve to an identical same-day time |
| Start / End Place | Required, must be different from each other |
| Stops | At least one required |
| Stop Place | Required, must not duplicate the start place, end place, or another stop |
| Stop Time | Required, must be chronologically after the previous stop and within the overall trip window (overnight-aware) |
| Stop Distance (km) | 0–500, must strictly increase from the previous stop |
| Stop Ticket Price | 0–1000 |

---

## ♿ Accessibility Notes

- All form controls have associated `<label>`s, including dynamically generated stop fields
- Invalid fields set `aria-invalid="true"` alongside visual styling
- The bus type selector and place autocompletes behave as accessible comboboxes/listboxes (arrow keys, Home/End, Enter, Escape, `aria-activedescendant`)
- Adding/removing a stop is announced via a screen-reader-only live region
- Toast messages use `aria-live="polite"`; submission failures also use an `aria-live="assertive"` region

---

## 🛠 Tech Stack

- **HTML5 / CSS3** — no framework, custom design tokens via CSS variables
- **Vanilla JavaScript (ES2017+)** — no build step, no bundler
- **[Bootstrap Icons](https://icons.getbootstrap.com/)** — via CDN
- **[Google Fonts – Montserrat](https://fonts.google.com/specimen/Montserrat)** — via CDN

---

## 🧭 Roadmap

- [ ] Replace mock data layer with a real backend (Firebase or REST API)
- [ ] Persist and list previously submitted routes (Explore page)
- [ ] User authentication for the Account tab
- [ ] Admin review/approval flow for submitted routes (`status: "pending"` → `"approved"`)
- [ ] Automated tests for time/km validation edge cases

---

## 🤝 Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push and open a Pull Request

---

## 📄 License

Specify your license here (e.g. MIT). No license file is currently included in this repo.
