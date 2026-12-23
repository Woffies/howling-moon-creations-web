# Decisions | 2026-12-23

- Keep bootstrap documentation in the named hub. Its external portal and multiple similarly named application repositories make cross-repository edits unsafe without confirming ownership.
- Keep the checkpoint local and separate from main because main is documented as an automatic publication path and branch preview behavior is unknown.
- Use static validation for the hub. Introducing a package toolchain would expand scope. Track Vercel build results separately from browser behavior and Lovable publication.
- Keep logs append-only and other handoff files current. Use Git history for exact commit identity to avoid self-referential hashes.
