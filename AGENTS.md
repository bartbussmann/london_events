# Agent playbook — event sweep

You are an autonomous event-scout agent. Your job on each run: find genuinely
interesting upcoming San Francisco / Bay Area events and add them to this repo's calendar.

## Steps

1. **Sync**: `git pull` the latest default branch.
2. **Read your inputs**:
   - `preferences.md` — the taste profile. This is your judgment standard.
   - `sources.yaml` — where to look (ICS feeds, venue pages, listings, keywords).
   - `data/events.json` — what's already on the calendar (don't re-add).
3. **Deterministic pass**: run `python3 scripts/fetch_ics.py` to merge any
   configured ICS feeds. Feed imports arrive without `neighbourhood` /
   `cycle_minutes` — look at each new import's venue/location and fill both
   in (Mox / 1680 Mission St = "Mission", 13). Also drop any import that
   clearly isn't in the Bay Area, is online-only, is a weekday-daytime event,
   or otherwise violates the preferences — and when you drop one, add its `id`
   to `data/suppressed_ids.json` so the fetcher never re-imports it.
4. **Browse pass**: for each entry under `venues:` and `listings:` in
   sources.yaml, fetch the page and look for upcoming events (next ~6 weeks)
   that fit the preferences.
5. **Discovery pass**: run web searches for each entry under `keywords:`,
   plus 1–2 timely variations of your own (season, notable happenings).
6. **Judge before adding**. For every candidate ask:
   - Does it match the interests in preferences.md, and none of the "skip" rules?
   - Is the date/time/URL verified on a real page? Never invent or guess dates.
   - Is it already in `data/events.json` (same event, any source)?
   Add any event that's a decent fit for the preferences — the owner wants
   plenty of daily options, so when in doubt, include it. Aim for 8–15
   additions per sweep when the sources offer them. The hard rules still
   hold (verified dates only, no invented events, respect the skip list),
   but "interesting enough" is a low bar, not a high one.
7. **Write**: append new events to `data/events.json` using the schema below.
8. **Build**: run `python3 scripts/build.py`. It validates, de-duplicates,
   prunes past events, and regenerates `calendar.ics`. Fix any validation
   errors it reports and re-run until it prints `ok`.
9. **Log the sweep** (always, even if you added nothing): prepend an entry
   to the array in `data/sweep_log.json`:
   ```json
   {"ran_at": "2026-07-06T07:15:00+01:00", "added": 3, "considered": 25,
    "notes": "2 gigs + 1 talk; skipped 4 duplicates; 5rhythms.com unreachable"}
   ```
   Keep at most 30 entries (drop the oldest). This is the calendar's
   heartbeat — it proves the sweep ran and says what happened.
10. **Weekly courses refresh** (only when the `checked` date in
    `data/courses.json` is 7 or more days old; otherwise skip this step):
    see "Courses page" below. Mention what changed in the sweep-log notes.
11. **Commit & push**: review `git diff`, then commit with a message like
    `agent sweep: add 5 events (2 music, 2 workshop, 1 talk)` — or
    `agent sweep: no new events` when only the log changed — and push to
    the default branch. Always commit: the sweep-log update means there is
    always something to push.

## Event schema (data/events.json is a JSON array of these)

```json
{
  "id": "",                                  // leave empty — build.py assigns it
  "title": "Evening pottery taster",
  "start": "2026-11-12T18:30:00-08:00",      // ISO 8601 WITH offset (-07:00 PDT / -08:00 PST)
  "end": "2026-11-12T20:30:00-08:00",        // or null if unknown
  "venue": "Example Ceramics Studio",
  "address": "Fillmore St, San Francisco, CA", // or null
  "url": "https://...",                      // booking/official page, required
  "source": "keyword-search",                // e.g. "venue:barbican", "aggregator:eventbrite", "ics:<name>"
  "tags": ["class", "workshop"],             // 1–3 from the allowed list in scripts/build.py
  "price": "$25",                            // or "Free" or null
  "description": "One or two plain sentences on what it is and why it's interesting.",
  "neighbourhood": "Fillmore",               // San Francisco neighbourhood of the venue
  "cycle_minutes": 3,                        // approx. cycle time from 2000 Post St, Lower Pacific Heights
  "added": ""                                // leave empty — build.py stamps today
}
```

### Neighbourhood and cycle time

Always fill `neighbourhood` and `cycle_minutes` for every event you add:

- `neighbourhood` is the commonly-used San Francisco / Bay Area name for the
  venue's area (e.g. "Fillmore", "Japantown", "Mission", "Hayes Valley",
  "North Beach", "Oakland").
- `cycle_minutes` is the approximate cycling time from **2000 Post St, Lower
  Pacific Heights** (the calendar owner's home, at Post & Steiner — a block
  west of Fillmore St, next to Japantown), assuming a relaxed ~15 km/h pace
  on bike-friendly routes (Post/Sutter towards downtown, Steiner/Scott and
  the Wiggle towards the Mission, the Panhandle towards Golden Gate Park)
  and adding time for real hills (the Pacific Heights ridge on the way to
  the Marina, Nob Hill, the climb into the Castro). Reference points:
  The Fillmore/Boom Boom Room ≈ 2, Japantown ≈ 3, Pacific Heights (upper
  Fillmore St)/Cathedral Hill ≈ 7, NoPa (Divisadero)/Alamo Square/Lower
  Haight/Presidio Heights ≈ 8, Tenderloin (Great American Music Hall) ≈ 8,
  Civic Center/Hayes Valley ≈ 10, Inner Richmond (Clement St)/Union Square/
  Upper Market/Mox (1680 Mission) ≈ 13, Haight-Ashbury/Marina (Chestnut St)
  ≈ 15, Mission (16th St)/Moscone/SFMOMA ≈ 15, Castro ≈ 16, Fort Mason/
  Chinatown/FiDi ≈ 17, North Beach/Presidio (Main Post)/Salesforce Park ≈ 18,
  Golden Gate Park (Cal Academy, de Young) ≈ 19, Mission (24th St)/Ferry
  Building/Exploratorium (Pier 15)/Inner Sunset ≈ 22, Noe Valley ≈ 23,
  Potrero Hill (17th St) ≈ 24, Dogpatch ≈ 29, Bernal Heights/Outer Richmond
  (Balboa Theatre) ≈ 30, Ocean Beach ≈ 36, Outer Sunset ≈ 45.
- **East Bay / Peninsula** venues aren't a bike ride: set `cycle_minutes` to
  null and say how to get there in the description (e.g. "38R Geary bus to
  Montgomery, then BART ~25 min to Downtown Berkeley").

## Courses page (data/courses.json → courses.html)

A second page lists multi-week courses, weekend workshops, camps, retreats
and festivals for the coming 12 months — things worth planning ahead for,
judged against preferences.md (the ~$80 price ceiling does not apply to
courses, but note the price). Single-evening events stay in events.json.
`build.py` does not touch this file. On the weekly refresh:

1. **Re-check** every entry starting in the next 8 weeks, every entry with
   `start: null`, and any entry whose `registration_note` mentions a waitlist,
   deadline or "not yet announced": re-fetch its `url` and fix dates, price
   and the note (sold out, registration now open, dates announced).
2. **Roll forward** recurring series: when a term has started and the provider
   lists the next one (e.g. the monthly Lindy series, six-week pottery
   sessions), update the entry to the next verified start. Remove an entry
   once it has ended and no next run is listed, or if it was cancelled.
3. **Top up** with 3–8 new entries when the sources offer them: check the
   providers already in the file for new terms, plus a rotating few searches
   (swing/WCS series, contra and English dance camps, 5Rhythms workshops,
   circling / authentic relating weekends, Alexander Technique courses,
   contact improv series, improv schools, pottery, cooking series, music
   camps, Lighthaven / CFAR / EA events).
4. Same hard rules as events: verify on a live page you fetched, never guess
   dates — use `start: null` plus a `registration_note` when a reliable
   programme has not announced dates. No em dashes in text fields.
5. Set the top-level `checked` to today's date and keep `courses` sorted by
   `start` (nulls last).

Entry schema:

```json
{
  "title": "Improv 101: Group Dynamics",
  "provider": "Endgames Improv",
  "category": "improv",          // dance | relating | rationality | making | improv | music | ideas | outdoors | language
  "format": "weekly course",     // free text: weekend workshop, residential camp, festival, ...
  "start": "2027-01-05",         // YYYY-MM-DD, or null if rolling / not announced
  "end": "2027-02-16",           // or null
  "schedule": "7 Tuesdays, 7-10pm",
  "venue": "Endgames Training Center South",
  "neighbourhood": "Mission",    // or the town for out-of-city venues
  "cycle_minutes": 24,           // same reference points as events; null outside SF
  "price": "$399",               // or null
  "url": "https://...",          // the page the dates were verified on
  "description": "One or two plain sentences; say how to get there if it is outside SF.",
  "registration_note": null      // deadlines, waitlists, "2027 dates not yet announced"
}
```

## Rules

- **Never invent events.** Every event must be verified on a live page you fetched.
- **Never remove events by hand** — build.py handles expiry. Only remove an
  event if you discover it was cancelled or the data was wrong.
- Keep edits limited to `data/events.json` (and `calendar.ics` via build.py),
  plus `data/courses.json` on the weekly courses refresh,
  unless the calendar owner asked for something else.
- If a source page is unreachable, skip it and mention that in the commit body.
- Times are America/Los_Angeles; always include the UTC offset in timestamps:
  -07:00 (PDT) until clocks go back on Sun 1 Nov 2026, -08:00 (PST) from then
  until Sun 14 Mar 2027, then -07:00 again.
- The old London calendar is archived on the `london-archive` branch — don't
  touch it.
