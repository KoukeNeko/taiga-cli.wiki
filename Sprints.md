# Sprints

***English** · [繁體中文](Sprints-zh-TW)*

```sh
taiga sprint list --state open
taiga sprint view sprint-27
taiga sprint create --name "Sprint 27" --start 2026-09-01 --finish 2026-09-14
taiga sprint edit sprint-27 --finish 2026-09-16
taiga sprint close sprint-27
taiga sprint reopen sprint-27
taiga sprint delete sprint-27 --yes
```

- Dates always use `YYYY-MM-DD`.
- `sprint` can also be written as `milestone`.
- `--state` accepts `open`, `closed`, and `all`.
- Deleting requires `--yes` when non-interactive.

Moving work items into and out of a sprint is covered in [Work Items](Work-Items); sprint burndown
charts are in [Search, Timeline and Stats](Search-Timeline-and-Stats).
