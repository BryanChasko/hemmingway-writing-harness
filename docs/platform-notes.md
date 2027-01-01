# platform notes

read 2026-12-31 from https://hemmingway.io/docs/. re-check before leaning on any value.

- endpoint `https://hemmingway.io/v1`, models `hemmingway-1.5` (default), `hemmingway-1`, `Hemmingway-Script`.
- pricing per 1M: input $0.72, cached input $0.072, output $2.70, thinking included.
- leave temperature out (tested default 1.0; lower reads less human).
- leave thinking at default (plain-writing line included). low reasoning effort cuts spend.
- `seed` gives repeatable sampling. `max_tokens` caps at 32768 with thinking counted inside.
- the reply `usage` object carries counts; print it with every call and log the dollars.
- keys start with `hemmingway_live_`, 10 per account, shown once, funding fixed at creation, revocable anytime.
- plan keys (plus/pro/max) share app allowance with no token bill; prepaid keys meter per token.
