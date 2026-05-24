# Changes Applied

Summary of all changes made during this sandbox session.

---

## 1. API contract alignment (frontend)

**Problem:** The frontend used incorrect response/request keys that did not match `DATA_CONTRACTS.md`.

**Changes in `frontend/app.js`:**

| Endpoint | Before | After |
|----------|--------|-------|
| `POST /api/offers/:offerId/generate-page` (response) | `data.page` | `data.draft` |
| `POST /api/pages/:id/save` (request) | `content`, `notes` | `html`, `promptNotes` |

Generate and save flows now match the documented API shape.

---

## 2. Unsaved changes confirmation modal

**Problem:** Users could switch offers, open another page, or generate a new page without being warned about unsaved edits.

**Changes:**

- **`frontend/index.html`** — Added modal markup with three actions: Save changes, Discard, Keep editing.
- **`frontend/styles.css`** — Added `.modal-overlay`, `.modal`, and `.modal-actions` styles.
- **`frontend/app.js`** — Added:
  - `confirmUnsavedChanges()` helper
  - Guards on `selectOffer()`, `openPage()`, and `generatePage()`
  - Escape key and backdrop click to cancel
  - Save button disabled in modal when no page exists yet to save

**Behavior:**

| Action | When modal appears |
|--------|-------------------|
| Switch offer | Any unsaved local edits |
| Open another saved page | Any unsaved local edits |
| Generate new page | Unsaved edits on a loaded draft |

| Modal option | Result |
|--------------|--------|
| Save changes | Saves current page, then continues navigation |
| Discard | Drops local edits, then continues |
| Keep editing | Closes modal, stays on current page |

---

## 3. Saved pages not loading on refresh (bug fix)

**Problem:** After a browser refresh, the remembered offer was selected but saved pages did not load. Switching away and back fixed it.

**Root cause:** `loadOffers()` set `state.selectedOfferId` before `init()` called `selectOffer()`. `selectOffer()` exits early when the offer is already selected, so `loadPages()` never ran.

**Fix in `frontend/app.js`:**

- `loadOffers()` now returns the initial offer id instead of setting `state.selectedOfferId`.
- `init()` passes that id into `selectOffer()`, which sets the offer and loads pages normally.

---

## 4. Export HTML button

**Problem:** Users could copy HTML to the clipboard but could not download it as a file.

**Changes:**

- **`frontend/index.html`** — Added **Export HTML** button next to Copy HTML.
- **`frontend/app.js`** — Added:
  - `exportHtml()` — downloads preview HTML via Blob + temporary anchor
  - `exportFilename()` — slugifies page title for the filename (e.g. `premium-founder-lp.html`)
  - Button disabled when no preview HTML is available

---

## 5. Editable page title (UI + backend + data contract)

**Problem:** All saved pages shared the same default name (e.g. "Founder Sprint Landing Page"), making it hard to tell drafts apart in the sidebar.

### UI

- **`frontend/index.html`** — Added **Page title** input with helper hint above the notes field.
- **`frontend/styles.css`** — Added `.title-input` and `.field-hint` styles.
- **`frontend/app.js`** — Added:
  - `state.pageTitle` for local title editing
  - Title input wired to page heading and dirty state
  - Save requires a non-empty trimmed title
  - Title loaded from `page.name` on open and from `draft.name` on generate
  - Export filename uses the current page title

### Backend

- **`server/store.js`** — Added:
  - `resolvePageTitle()` — reads `title` from save request body, persists as page `name`
  - `savePage()` — updates `name` on both create and update
  - `generateDraft()` — default draft name is now `<offer name> · <local timestamp>` instead of a generic landing page label

### Data contract

- **`DATA_CONTRACTS.md`** — Updated:
  - Save request includes required `title` field
  - Documented that `title` is persisted as `name` in page responses
  - Generate response examples use timestamp-based default draft names
  - Precedence rules note that saved pages own the display title (`name`)

**Example save request:**

```json
{
  "html": "<!doctype html>...</html>",
  "promptNotes": "Premium direct response angle",
  "title": "Premium founder LP — April launch"
}
```

---

## Files modified

| File | Changes |
|------|---------|
| `frontend/app.js` | API keys, unsaved modal, init fix, export, page title |
| `frontend/index.html` | Unsaved modal, export button, page title input |
| `frontend/styles.css` | Modal styles, title input styles |
| `server/store.js` | Title on save, timestamp-based draft names |
| `DATA_CONTRACTS.md` | Save `title` field, draft naming, precedence rules |

## Files not modified

| File | Notes |
|------|-------|
| `server/server.js` | No changes required; routes already matched contracts |
| `README.md`, `CANDIDATE_PROMPT.md`, etc. | Unchanged |

---

## Quick test checklist

- [ ] Generate a landing page — preview and draft load correctly
- [ ] Save with a custom title — appears in Saved Pages list with that title
- [ ] Refresh browser — saved pages load for the remembered offer
- [ ] Edit notes/title, switch offer — unsaved changes modal appears
- [ ] Export HTML — downloads an `.html` file
- [ ] Copy HTML — still works as before
