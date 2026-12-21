# AGENTS.md

Agent-facing notes for the NodeConf EU 2026 website.

## Project Summary

- Repository purpose: website for NodeConf EU. The current edition (2027) is at the root; past editions are archived under a year prefix (`/2026`, `app/2026/`, `content/2026/`, `public/2026/`).
- 2027 status: 14-15 September 2027, tickets on sale at https://ti.to/apropos/nodeconf-eu-2027, same venue (Hotel Savoia Regency, Bologna). Both live in `ticketsUrl` and `eventDates` in `app/event.ts`; the home page CTA and kicker read from them.
- Old 2026 URLs (`/program`, `/speakers`, `/photos/*`, `/app`, `/program.ics`, …) are 307-redirected to `/2026/...` by `redirects()` in `next.config.ts`. Remove an entry there before reusing that path for 2027. `public/sw.js` is a retirement worker that unregisters the old `/app`-scoped service worker.
- Hosted on Cloudflare Workers via `vinext deploy`.

## Stack

- Framework: vinext (Next.js App Router reimplemented on Vite) + React 19.
- Language: TypeScript.
- Deployment: Cloudflare Workers (`@cloudflare/vite-plugin`, `wrangler`).

## Important Files

- `app/page.tsx`: the 2027 home page (client component for theme switching). It highlights the 2026 YouTube playlist (`#recordings`). `app/event.ts` holds the 2027 ticket link, dates, venue and sponsor tier names.
- `app/2026/page.tsx`: the archived 2026 home; `app/2026/layout.tsx` sets its metadata (`/2026/og.png`). `app/2026/event.ts` holds the 2026 livestream constants and the YouTube playlist (`playlistUrl`, `videoUrl()`).
- `app/shared.tsx`: icons, theme hook, and the edition-aware `SiteHeader`/`SiteFooter` (pass `edition="2026"` on archived pages).
- `app/layout.tsx`: root HTML shell, metadata, favicon, and inline theme bootstrap that prevents flash on load.
- `app/globals.css`: tokens, theming, typography, and component/layout styling.
- `vite.config.ts`: vinext + RSC + Cloudflare plugin wiring.
- `wrangler.jsonc`: Cloudflare Worker config.
- `worker/index.ts`: Worker entry handling image optimization and delegating the rest to vinext.
- `scripts/check-content.ts`: validates the content graph of every `content/<year>/` that has a `program.yaml` (program ↔ speakers ↔ talks references, anchor uniqueness, title drift, schedule times, speaker photos). Runs on `npm run check`, `npm test`, and before every build.
- `test/content.test.ts`: tests for the above, using temporary fixtures that break the graph on purpose.
- `vite-content-plugin.ts`: build-time loader that inlines `*.yaml`/`*.yml` as data and renders `*.md` (YAML frontmatter + `marked` body) to `{ ...frontmatter, html }`. Runs during the build, so no YAML/Markdown parser ships to the worker.
- `content/2026/program.yaml`: the talk schedule, rendered by `app/2026/program/page.tsx`.
- `content/2026/speakers/*.md`: one file per speaker (frontmatter + Markdown bio), rendered by `app/2026/speakers/page.tsx`. Files starting with `_` (e.g. `_template.md`) are ignored; the filename is the speaker id used by `speakerId` in `program.yaml` and in `content/2026/talks/*.md`. Speakers are listed alphabetically by name, and each card links its talks to `/2026/program#<talkId>`.
- Co-presented talks: the extra speakers go in `coSpeakerIds` on both the talk file and its session in `program.yaml` (the checker fails if the two lists differ). The program page reads their names from their speaker files and joins them with `&`; the talk shows up on every listed speaker's card.
- `content/2026/talks/*.md`: one file per talk (frontmatter + Markdown abstract). The filename is the talk id used by `talkId` in `program.yaml`; sessions with a `talkId` expand in place on the program page to reveal the abstract. Abstracts live here only — speaker bios stay biographical so the text is not duplicated across the two pages. The optional `video` field (quoted YouTube id) links the talk to its recording on the program page, speaker card, attendee app and `.ics`; the checker validates its format.
- Photos (`/2026/photos`): the JPEGs live in the `nodeconf-eu-photos` R2 bucket (binding `PHOTOS`), not in the repo, keyed `<album date>/<file>.jpg`. `app/2026/photos/page.tsx` is a server component that lists the bucket per request (edge-cached ~60s) via `app/2026/photos/photo-store.ts`, so uploads appear without a redeploy; `app/2026/photos/gallery.tsx` is the client grid + PhotoSwipe lightbox. Albums are declared by `content/2026/photos/<date>/_album.md` (title/date/weekday, plus `photographer`/`photographerUrl` for the credit shown under the album, in the lightbox and in the app), loaded by `app/2026/photos/albums.ts` — a bucket prefix without one is not shown. `app/2026/photos/pick.json` returns one photo (`?mode=latest` by R2 upload time, or `?mode=random`) for the attendee app's photo-wall card. Dimensions are parsed from each JPEG header with `image-size` and cached in `_index/<date>.json`; thumbnails are made on first request by the `IMAGES` binding and stored under `_thumbs/`. Originals are served by `app/2026/photos/full/[...key]`, thumbnails by `app/2026/photos/thumb/[...key]`, both with `?v=<etag>` immutable caching. Local dev uses miniflare's R2/Images emulation (seed with `wrangler r2 object put nodeconf-eu-photos/<key> --file … --local`); its Images emulation ignores `fit`, so local thumbnails are letterboxed squares.
- `scripts/upload-photos.ts` (`npm run photos:upload -- <date> <files|folders>`): the photographer's upload tool. Dependency-free (Node built-ins, hand-rolled SigV4, tested in `test/upload-photos.test.ts`) so it can be run standalone. Authenticates to R2's S3 API with `R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY` (env or `./.env`) from a bucket-scoped "Object Read & Write" R2 API token; skips files already uploaded; `--delete` removes photos.

- Attendee app (`/2026/app`): a phone-sized, installable program. `app/2026/app/page.tsx` sets the metadata/viewport and links `public/2026/app.webmanifest` (scope `/2026/app`, so only this page is installable); `app/2026/app/attendee-app.tsx` is the client UI (day tabs, now/next, starred sessions in `localStorage` under `nodeconf-app-stars`, Watch Live, install prompt); `app/2026/app/schedule.ts` holds the pure time logic (Bologna wall clock, now/next), tested in `test/attendee-schedule.test.ts`. Data comes from `app/2026/program-data.ts`, so program edits flow through automatically. `public/2026/sw.js` provides offline support (network-first `/2026/app` with a 3.5 s fallback, cache-first `/assets/*`) and is only registered in production builds — test offline with `npm run build && npx vite preview` (runs the built Worker in workerd; `npm run start` cannot load `cloudflare:workers`), not `npm run dev`. Bump `VERSION` in `sw.js` when changing its caching rules. Icons live in `public/2026/app-icons/`. Livestream constants shared with the 2026 home page are in `app/2026/event.ts`.

## Commands

- Install dependencies: `npm install`
- Start dev server: `npm run dev`
- Build production bundle: `npm run build`
- Local production server: `npm run start`
- Deploy to Cloudflare Workers: `npm run deploy`

## Theming

- Theme is `light` or `dark`, persisted in `localStorage` under `nodeconf-theme`.
- The inline script in `app/layout.tsx` sets `data-theme` on `<html>` before paint to avoid a flash.
- `app/page.tsx` mirrors the resolved theme via state and reapplies the attribute for client-side toggles.

## Design And Content Notes

- The site is intentionally a single page because most conference actions point to external destinations.
- Keep copy attendee-facing, not builder-facing.
- The visual direction lightly references Node.js branding without turning into a clone.
- Light and dark themes are both supported and should remain visually coherent.
- Action icons use brand-aware or intent-aware colors rather than a single accent color.

## Sponsor Section Notes

- Sponsor tiers are data-driven from `sponsorTiers` in `app/2026/sponsors.tsx` (2026) and `sponsorTiers2027` in `app/event.ts` (2027, same `SponsorTier` shape; a tier with an empty `sponsors` list shows the "To be announced soon" placeholder).
- Some sponsor logos need dark-mode support via logo frame treatments instead of blanket filters.
- Single-color logos instead set `logoDark` alongside `logo`, which renders both assets and swaps them on the theme (`sponsor-logo-variant-light` / `-dark`).
- Empty sponsor tiers should align visually with populated tiers.

## Validation Expectations

- For content changes (`content/**`), run `npm test`. `npm run check` alone runs
  just the integrity checks; `npm run build` runs them automatically via
  `prebuild`, so a broken `speakerId`/`talkId` fails the build instead of
  silently rendering a session with no abstract or a link to a missing anchor.
- For UI changes, prefer validating with:
  - `npm run build`
  - browser verification (`npm run dev`) when layout, theming, or accessibility is affected

## Editing Guidance

- Prefer minimal, targeted edits.
- Preserve the existing attendee-facing tone.
- Do not introduce a custom worker entry pattern (`getPlatformProxy`, etc.) for Cloudflare bindings — use `import { env } from "cloudflare:workers"` instead, per the migrate-to-vinext skill.
