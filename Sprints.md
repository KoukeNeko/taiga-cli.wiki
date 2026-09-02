# Sprints

***English** · [繁體中文](Sprints-zh-TW)*

```sh
aihki sprint list --state open
aihki sprint view sprint-27
aihki sprint create --name "Sprint 27" --start 2026-09-01 --finish 2026-09-14
aihki sprint edit sprint-27 --finish 2026-09-16
aihki sprint close sprint-27
aihki sprint reopen sprint-27
aihki sprint delete sprint-27 --yes
```

- Dates always use `YYYY-MM-DD`.
- `sprint` can also be written as `milestone`.
- `--state` accepts `open`, `closed`, and `all`.
- Deleting requires `--yes` when non-interactive.

Moving work items into and out of a sprint is covered in [Work Items](Work-Items); sprint burndown
charts are in [Search, Timeline and Stats](Search-Timeline-and-Stats).
