# Repair assessment

1. P0 Identify the serving repository, revision and host before changes. Follow NEXT_ACTION.md. Preserve the distinction between hub and app.
2. P0 Diagnose the two failed installs if this is the release path. Compare the first actionable npm error, lockfile, Node version and package manager with the last READY revision. Require a reproducible clean build before release.
3. P1 Reproduce sign-in on an authorized nonproduction instance at 320 and 390 px and desktop. Check keyboard overlap, scroll reachability, busy/error recovery, password login, Google callback and session persistence with test identities.
4. P1 Trace the intended community entry to /map or /community. Check marker counts against approved fixtures, filter reset, empty and coming-soon states, resize and touch interaction.
5. P2 Confirm expected display zone. Round-trip UTC fixtures across midnight and both America/New_York DST transitions in two browser zones. Distinguish date-only values from instants.
6. P2 Test hub dialog by keyboard, external navigation, direct route reloads and console errors. Assess a direct link fallback if needed.

Only the failed installs and JS dependency have concrete evidence here. Reproduce other issues before proposing fixes.
