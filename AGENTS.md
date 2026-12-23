# Hicurious operating rules

Scope covers this entire repository. Start with git status -sb, git branch -vv and git log -1. Verify the repository, branch and task before editing. Read docs/codex/NEXT_ACTION.md and the five companion files. Check hikari/DEPLOY.md before any hosting work.

- Never deploy to production without explicit human approval. Treat merging or pushing to main as publishing. Check branch automation before pushing. Keep changes on a dedicated working branch.
- Prefer small, reversible changes. Preserve working behavior unless explicitly asked to replace it. Leave unrelated work untouched.
- Never delete user content, production data, secrets or infrastructure. Never rewrite Git history or force push.
- Never expose credentials, API keys, tokens or personal information in files, logs, commits or reports. Treat tracked files as potentially public.
- Document uncertainty and supporting evidence instead of guessing destructively. Stop the affected work safely when blocked. Record the required access or decision in BLOCKERS.md. Never bypass permissions or missing credentials.
- Test changes before calling them complete. Follow CURRENT_STATE.md and record failures, omissions and evidence. Do not exercise production writes for diagnostics.
- Before pausing, refresh relevant state files, append dated findings to WORK_LOG.md and leave one executable next step with a completion condition. Review git diff --cached and git diff --cached --check. Commit only intended files in logical checkpoints. Record the branch and base so git log can identify the checkpoint.
