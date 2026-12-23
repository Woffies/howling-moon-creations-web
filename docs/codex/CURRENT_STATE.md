# State on 2026-12-23

Woffies/howling-moon-creations-web at d06d9d4. Default main plus ten remote working branches under hikari/ and docs/. Bootstrap branch codex/shadows-bootstrap is local. Use git log -1 on that branch to identify the handoff commit.

## Hub

Static HTML with inline styles and scripts at /, /hikari/ and /yugen/, local art and audio, and a versioned site ZIP. Root index.html lines 361, 527 and 610-620 define a # card, JavaScript dialog and external link to https://maritime-ghosts-map.lovable.app. Without JS the card has no direct destination. No local sign-in, community map or time-zone service identified.

hikari/DEPLOY.md documents Porkbun GitHub Connect auto-publishing main for the room. Treat main as production. No tracked Vercel config, package manifest or CI workflow on the inspected hub tree. No matching hub project in the connected Vercel team.

## Validation

Hub install, lint, typecheck, test and build have no configured commands. Static files need no compilation. Run git diff --cached --check before commit and git show --check HEAD afterward. From the root, run this read-only inline script syntax check with Node in PowerShell.

    node -e "for(const f of ['index.html','hikari/index.html','yugen/index.html'])for(const m of require('fs').readFileSync(f,'utf8').matchAll(/<script[^>]*>([\s\S]*?)<\/script>/gi))new (require('vm').Script)(m[1])"

All three parsed under Node 20.12.2. All 22 checked literal local href/src paths and fragments resolved. No confirmed hub route failure. Dynamic navigation, visual layout and authentication were not exercised.

## Separate application evidence

Vercel history in the connected team showed eight production records from main and no preview records. Preview availability is unconfirmed. Both projects use TanStack Start and correspond to separate Woffies repositories.

- maritime-ghosts-map-6a53f5bf had three READY records followed by ERROR at d1b0f4a5 and 3306dbdc. Both logs report npm install exit 1. Underlying cause unknown.
- maritime-ghosts-map-2ecfe91b had three READY records. This does not establish which app is live.

GitHub at 6a53f5bf repository revision 3306dbdc identifies Shadows & Beacons. Vercel attempted npm install. package.json defines npm run dev, npm run lint, npm run build and npm run preview (local Vite). No dedicated test or typecheck script. Confirm package manager and lockfile before installing. No app commands executed locally.

src/routes/auth.tsx uses Supabase password login and Lovable Google OAuth. Route tree includes /auth/callback. src/routes/map.tsx renders filtered RegionMap from components/MaineMap at 62vh with state-specific coming-soon logic. /community has separate content. The oath timestamp uses ISO UTC. Display policy remains unknown. No confirmation that this revision backs the linked app. See BLOCKERS.md.
