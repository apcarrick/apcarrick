# Alex Carrick

I design, build and run software products on my own, from the first commit to production support.
Most of my repositories are private, so this page describes what is in them.

## DynastyDesk

**A Discord bot and web dashboard for online college football dynasty leagues.**
[dynastydesk.gg](https://dynastydesk.gg)

Commissioners use it to run a league: schedules, weekly deadlines, results, recruiting, records
and written weekly recaps. Players enter stats by uploading screenshots of the game.

- **Scale:** 246 releases in under seven months, about 134,000 lines of JavaScript and TypeScript,
  53 database models, 73 web pages and 102 API routes. More than 300 leagues created and more
  than 6,000 players tracked.
- **Stack:** Node, discord.js, Next.js 16, React 19, Tailwind, Prisma, PostgreSQL, Tesseract.js,
  Claude API, Vitest, GitHub Actions, Railway.

Some of the engineering I am proud of:

- **Screenshot OCR that knows when it is wrong.** The OCR engine misreads some digits with high
  confidence, so confidence alone cannot catch them. Each stat row is checked against its own
  arithmetic, and only the fields that fail go to a vision model for a second read.
- **A correction loop.** Every user edit to an OCR result is logged and read back as an alias on
  the next upload, so accuracy improves from normal use. More than 12,000 corrections so far.
- **Undo for a destructive operation.** Advancing a league's week changes many tables. A snapshot
  is taken first, the advance refuses to run without it, and a commissioner can restore it.
- **Two services, one database.** The web app cannot reach Discord, so it leaves requests in an
  outbox that the bot delivers. Delivery is safe against crashes and never floods after an outage.
- **Releases driven by the changelog.** Pushing a changelog entry tags the release, announces it
  and rebuilds the public changelog page.
- **Monitoring for jobs that pass but do nothing.** Scheduled jobs check their own outcome and
  alert me through a path that works when the main service is down.

## Playcaller

**A play library and game-week toolkit for high-school football coaches.**
[playcaller.apcarrick.workers.dev](https://playcaller.apcarrick.workers.dev)

It prints quarterback wrist-coach cards, call sheets and practice scripts, suggests calls from
scouting answers, and tracks what worked across a season.

- **Stack:** plain JavaScript with type checking, no framework and no dependencies. Cloudflare
  Workers, Supabase.
- **One self-contained page** that works offline, because the user is a coach, not a developer.
- **Print output is tested by measurement.** The test suite renders each document to PDF and
  checks page count, page size and where the ink lands, in inches.
- **Imports game data from spreadsheet exports** in the browser, with no library.
- **Coaching rules are data,** so a coach can write their own without code.

## Banta

**An accreditation tracker for a fraternity chapter.**

It turns a national organization's annual accreditation program into a tracked list with owners,
due dates, reminder emails and handoff notes between outgoing and incoming officers.

- **Stack:** Next.js 16, TypeScript, NextAuth, Prisma, PostgreSQL, Claude API, Railway.
- **The rulebook is code with a test** that checks every point total against the published guide.
- **Next year's rules need no code change.** An admin uploads the new guide, a model extracts it
  into a proposal, and a person approves the diff before it goes live.
- **Scheduled email that never sends twice,** aware of each chapter's timezone.

## Moostrasza

**A Discord bot for a World of Warcraft guild.**

Roster sync from Blizzard's API, in-game rank to Discord role mapping, event sign-ups with live
group composition, loot offers, profession lookup and a voice soundboard.

- **Stack:** Node, discord.js (including voice), Prisma, PostgreSQL, Railway.
- **Built against an undocumented API,** with a probe tool and a manual import as the fallback.
- **Works around a read-only game.** A requested rank change becomes an officer task that closes
  itself when the next sync sees the change made in-game.

## Flexbone101 publisher

**Automation for a YouTube football film series I produce.**

One command schedules an episode: title, description, chapters, thumbnail, playlist and social
posts. It reads chapter markers straight from the video editing project.

- **Stack:** Node with zero dependencies, YouTube Data API, Buffer API.
- **Previews every change** and acts only on approval, because it publishes to public accounts.

## How I work

- I ship small and often, and I automate the release so that stays cheap.
- I keep one source of truth per concept and add tests that fail when a second copy appears.
- I build a measuring tool first when a problem resists guessing.
- I use AI coding agents heavily and have built the process that keeps that reliable: isolated
  worktrees for parallel sessions, written project guides, and verification before anything ships.

Happy to walk through any of this code in an interview.
