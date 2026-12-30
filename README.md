# Ripple: from a photo to the right office

Students photograph a broken thing on campus. Ripple writes the report, spots duplicates, sends it to the right office, and tells everyone who reported it when it is fixed.

Built by three people in 24 hours at the AI@USC Hackathon, November 2026, with 90 teams taking part.

**[Read the case study and try the routing rules](https://parshvacancodeit.github.io/work/ripple.html)**

## The loop

1. **Photo.** Faces are blurred on the phone before anything uploads.
2. **Report.** Claude fills in the category, title, description and priority. The student can change all of it.
3. **Duplicates.** Recent reports from the same place are compared, and the student decides if it is the same problem.
4. **Work order.** Rules choose the office, Claude drafts the text, and a supervisor approves it.
5. **Fix check.** The office uploads an after photo. Claude compares it with the first, and a person confirms.
6. **Fixed.** Every phone that reported it gets an alert.

## Two decisions we would make again

**AI suggests, rules decide.** The model names the type of problem. A plain rule table picks the office from 118 campus places and 12 offices, so it can always explain why. See [docs/ROUTING.md](docs/ROUTING.md).

**AI is never required.** If a Claude call fails, the student gets a manual form and the work order comes from a template. `scripts/test-routes-offline.mjs` checks this by pointing the API client at a dead port.

## Run it

You need Node 20, a Supabase project and an Anthropic API key.

```bash
npm install
cp .env.example .env.local     # fill in your keys
npm run dev
```

Create the tables with the files in `supabase/`, starting with `schema.sql` and `seed.sql`.

## Who built what

- **[Parshva Patel](https://github.com/Parshvacancodeit)** (team lead): campus map, report flow, building detection, place-based routing, live updates and the admin console
- **[Bhavya Patel](https://github.com/BhavyaPatel19)**: Claude integration, duplicate matching, face blurring, the office approval loop, triage and tests
- Built together with a third teammate

This was a hackathon project. It uses placeholder office contacts and has not been adopted by USC.

**Stack:** Next.js, TypeScript, Supabase, Claude API, MediaPipe, MapLibre. Building data is from OpenStreetMap contributors, under ODbL. The original build plan is in [docs/HACKATHON_PLAN.md](docs/HACKATHON_PLAN.md).
