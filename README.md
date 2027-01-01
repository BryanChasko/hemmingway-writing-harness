# hemmingway writing harness

dispatch log and organization for writing with hemmingway through strands agents. one gpu-instance blog post paid for this setup; the pattern now serves every harness that ships prose.

## the setup in one table

| fact    | value                                                                        |
| ------- | ---------------------------------------------------------------------------- |
| api     | openai-compatible at `https://hemmingway.io/v1`                              |
| model   | `hemmingway-1.5` (262k context, default thinking carries the plain-writing line) |
| funding | prepaid credit from $5, key named `muse-code-key`, env only, never in a file |
| control | strands agent on nova plans, hemmingway rides as tool or sub-model only      |
| gates   | local WRITING.md gates run before and after every pass                       |

full platform notes live in [docs/platform-notes.md](docs/platform-notes.md). key handling lives in [docs/key-management.md](docs/key-management.md). every measured spend line lives in [runs/](runs/README.md).

## how a pass runs

1. draft lands in house shape (short sentences, named subjects, ascii).
2. hemmingway polishes one section at a time with a tight system prompt and a seed.
3. a deterministic ascii fold straightens quotes and dashes.
4. local gates run on the output. a human diff decides what stays.

the agent variant (strands `OpenAIModel` at the hemmingway base url) proved out on 2026-12-31 with a live polished sentence back. bedrock stays on nova models only.

## drift watch

hemmingway drops example ids, mints curly quotes, turns numbers into words, and adds vague fill. the prompt forbids all four, the fold fixes the characters, and the gates catch the rest. details in the runbook: `runbooks/hemmingway.md` in chasko-labs/agent-runbooks (canonical copy, linked not copied).

## status

see [STATUS.md](STATUS.md) for unit state.
