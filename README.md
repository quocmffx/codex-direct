# codex-direct

A small Claude Code skill that lets Claude call Codex itself, without a relay subagent in between.

OpenAI's official plugin sends `/codex:rescue` through a Sonnet subagent that forwards your request to a script and returns the output. That is a sensible default. If you work alone in one session, Claude can run the same script itself: it already knows the task, and it is the one that has to check the answer.

| | `/codex:rescue` | `codex-direct` |
|---|---|---|
| Path | Claude → Sonnet subagent → script → Codex | Claude → script → Codex |
| Who writes the brief | Claude, and the subagent may tighten it | Claude |
| File access | Write by default, unless you ask for read-only | Read-only by default, write when you ask for changes |
| Who checks the result | The subagent is told not to | Claude is told to check cited lines and diffs |

It uses the same Codex account, the same model settings and the same limits. The official commands such as `/codex:review` keep working.

## Install

You need the [official Codex plugin](https://github.com/openai/codex-plugin-cc) first:

```
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
/codex:setup
```

Then:

```
/plugin marketplace add quocmffx/codex-direct
/plugin install codex-direct@quocmffx
```

Say "ask Codex why this test is flaky" or "give this fix to Codex", or type `/codex-direct:codex <task>`.

## Data

- The brief Claude writes, and any project files Codex reads while working, go to OpenAI under your own Codex account and its data settings. Nothing goes to any other service.
- The skill runs no server and collects nothing. It writes the brief to a temporary file and deletes it after the run. The official plugin keeps its own job records on your machine.
- The skill tells Claude not to put secrets in the brief. Codex can still read files in the folder you point it at.

## Limits

- It depends on the official plugin's internal script (`codex-companion.mjs`), written against version 1.0.6. An update there can break it. If that happens, use `/codex:rescue` and open an issue here.
- The commands need Bash. On Windows that means Git Bash. It has only been tried on Windows 11.
- Use the subagent instead when it has real work to do, such as running a long test suite and summarising the logs.

Unofficial. Not affiliated with OpenAI or Anthropic. MIT license.
