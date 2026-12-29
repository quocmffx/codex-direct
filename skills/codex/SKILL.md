---
name: codex
description: Ask Codex a question or hand it a coding task by calling the official Codex plugin script directly, with no relay subagent. Sends the brief to OpenAI. Use only when the user asks for Codex, for example "ask Codex", "give this to Codex", "get a second opinion from Codex", or wants to continue earlier Codex work.
---

# Codex, called directly

Use this only when the user asked for Codex: it sends the brief, and any project files Codex reads, to OpenAI under the user's own Codex account.

You write the brief, run one command, and check the result yourself, so no subagent is needed in between. If the user asks for `/codex:rescue` or another Codex command, use that instead.

## 1. Write the brief

Codex cannot see this conversation. State the goal, which files are in scope, what done looks like, how to verify it, and what is off limits. Ask for a short answer with `file:line` references. Never put secrets in the brief.

## 2. Run it (Bash)

```bash
CX="$(ls -d "${CLAUDE_CONFIG_DIR:-$HOME/.claude}"/plugins/cache/openai-codex/codex/*/scripts/codex-companion.mjs 2>/dev/null | sort -V | tail -1)"
[ -n "$CX" ] || { echo "Codex plugin not found"; exit 1; }
BRIEF="$(mktemp)"
cat > "$BRIEF" <<'BRIEF_END'
<the brief>
BRIEF_END
node "$CX" task -C "<project folder>" --prompt-file "$BRIEF"
STATUS=$?
rm -f "$BRIEF"
exit $STATUS
```

| Situation | Change |
|---|---|
| Question, diagnosis, second opinion | Nothing: the script is read-only by default |
| The user asked Codex to change files | Add `--write` |
| Continue the previous Codex task | Add `--resume-last` |
| Likely to take more than two minutes | Run the command with Bash `run_in_background` |
| The user named a model or effort | Add `--model <name>` or `--effort <level>`; otherwise leave both out |

Before `--write`, run `git status` so you can tell Codex's changes from work already in progress. Do not edit the same files while it runs.

## 3. Check the result

- Empty output is a failure, even with exit code 0.
- Answer: open the lines it cites before you repeat a claim as fact.
- Edits: read the diff and run the relevant test. Codex saying it is done is not proof.
- Tell the user what Codex found and what you checked yourself.

## If it does not run

- `Codex plugin not found`: ask the user to run `/plugin marketplace add openai/codex-plugin-cc`, then `/plugin install codex@openai-codex`, then `/codex:setup`.
- Not signed in: ask the user to run `codex login`.
- Unknown option or changed usage after a plugin update: use `/codex:rescue` for now and tell the user this skill needs updating.
