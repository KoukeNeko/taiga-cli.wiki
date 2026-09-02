# Sprints

*[English](Sprints) · **繁體中文***

```sh
aihki sprint list --state open
aihki sprint view sprint-27
aihki sprint create --name "Sprint 27" --start 2026-09-01 --finish 2026-09-14
aihki sprint edit sprint-27 --finish 2026-09-16
aihki sprint close sprint-27
aihki sprint reopen sprint-27
aihki sprint delete sprint-27 --yes
```

- 日期一律使用 `YYYY-MM-DD`。
- `sprint` 也可以寫成 `milestone`。
- `--state` 接受 `open`、`closed` 與 `all`。
- 非互動刪除必須提供 `--yes`。

把工作項目移進或移出 Sprint 的方式見 [Work Items](Work-Items-zh-TW)；Sprint 燃盡圖見
[Search, Timeline and Stats](Search-Timeline-and-Stats-zh-TW)。
