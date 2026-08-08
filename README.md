# Work Time Calculator

A single-file web app that turns an attendance API response into a work-time
breakdown: how long you have worked, how much break you took, and what time you
can leave to complete the 8-hour day.

Open `index.html` in any browser. No build step, no dependencies, no server.

## Usage

1. **Part 1** — paste the `/my-today` API response into the textarea and press
   **Submit** (or `Ctrl` + `Enter`).
2. **Part 2** — the breakdown appears below: completed hours, a filling progress
   loader, punch in / punch out / break cards, a day timeline, and the
   session-by-session flow ending in your expected leave time.

Two buttons load sample payloads if you just want to see it work.

## Expected input

```json
{
  "status": "working",
  "current_session": {
    "id": 119688,
    "punch_in": "2026-08-08T11:39:00+05:30",
    "punch_out": null,
    "duration_minutes": null
  },
  "sessions_today": [
    {
      "id": 119688,
      "punch_in": "2026-08-08T11:39:00+05:30",
      "punch_out": null,
      "duration_minutes": null
    }
  ],
  "total_today_minutes": 0,
  "target_minutes": 480,
  "break_minutes": 0
}
```

The parser is deliberately tolerant. It also accepts `sessions`, a lone
`current_session`, root-level `punch_in` / `punch_out`, camelCase spellings
(`punchIn`, `targetMinutes`), and times given as ISO strings, epoch seconds or
milliseconds, or bare `HH:mm` / `hh:mm AM`.

## Rules

- **Break time is unpaid.** The 8 hours must be *worked*, so a break pushes your
  leave time later: `leave = punch in + 8h + break`.
- **`target_minutes` sets the goal**, falling back to 480 (8h) when absent. Send
  540 and the whole UI retargets to 9h.
- **Breaks are the gaps between sessions.** If the server's `break_minutes` is
  larger than the visible gaps, the larger value wins so a logged break is never
  under-counted, and the discrepancy is flagged on screen.
- **Times display in the offset carried by the timestamps** (`+05:30` above), so
  11:39 reads as 11:39 in any browser's time zone. Arithmetic runs on absolute
  instants.
- **An open session ticks live** only when the record is from today. A session
  left open on a past date counts as zero and is flagged.
- **Elapsed time floors, remaining time rounds up**, so the two always add up to
  the target rather than reading `3h 00m worked / 4h 59m left`.
