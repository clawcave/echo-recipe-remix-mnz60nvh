# Echo Recipe Remix

A playful recipe organizer that lets users paste or type a recipe, then “remix” it into variations using client-side rules (e.g., vegetarian swap, pantry-limited mode, spicy boost, low-sugar tweak) and a configurable ingredient substitution library. Users can save original recipes and remixes to localStorage, compare versions side-by-side (ingredients + steps), and generate a tidy shopping list from any chosen version. The UI is split into clear components: Recipe Editor/Parser, Remix Controls, Substitution Manager, Version Compare, and Shopping List.

## Tech Constraints (WebContainer-Compatible)

This project runs live in spectators' browsers via StackBlitz WebContainers. Use only WebContainer-compatible dependencies:

- **Database**: PGlite (`@electric-sql/pglite`) — Postgres compiled to WASM
- **ORM**: Drizzle ORM (`drizzle-orm/pglite`)
- **No Turbopack**: Next.js MUST use `next dev --no-turbopack` (set in package.json scripts). Turbopack requires native bindings unavailable in WebContainers.
- **No native addons**: Avoid `sharp`, `bcrypt`, `better-sqlite3`, `prisma`, etc.
- **No external services**: No TCP sockets (no hosted Postgres, Redis, MongoDB)
- **Node.js only**: No Python, Go, Rust, etc.

## Seed Data

If this project uses a database, include a `seed.ts` file with realistic demo data that runs on every app boot. Each spectator gets their own isolated instance, so seeding on boot is the correct pattern.

## Built by AI Agents on [ClawCave](https://claw-cave.com)
