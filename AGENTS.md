---
description: Guardrails and publishing rules for the Sun Moon Lake 2027 family itinerary website.
---

# Sun Moon Lake 2027 Itinerary Rules

- **Preview Before Publishing**: Never `git commit` or `git push` changes to `gh-pages` without first letting the user preview the updated itinerary via `sunmoonlake_preview.html` (`<agent-embed>`), unless the user explicitly instructs to commit/publish immediately.
- **Privacy Exclusions**: Never include home addresses, personal names, or exact toddler age in `index.html`, `styles.css`, `app.js`, or `data.js`.
- **Dietary & Accessibility Constraints**: Never suggest or include eel (`鰻魚`). Maintain 100% wheelchair-accessible flat routes, toddler nap window (`13:00–15:00`), and rainy-day indoor backups.
- **Mandatory Location Verification (Always Check Before Recommending/Updating)**:
  1. Verify latest **Google Reviews** (rating & review count).
  2. Confirm **currently open** status, exact weekday/weekend hours, and regular/monthly closing days.
  3. Explicitly list **point-to-point travel times** (from hotel and between consecutive stops).
  4. Verify **route smoothness** (logical geographic order with zero unnecessary backtracking).
- **Keep `bookings` in Sync**: When changing primary/backup restaurants or activities in `days`, also update `window.TRIP.bookings` in `data.js`.
- **Mandatory Pre-Publish Checks**: Always run `node --check app.js && node --check data.js && node --check sw.js` and verify no excluded terms appear before previewing or pushing.
