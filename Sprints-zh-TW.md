# Sprints

*[English](Sprints) · **繁體中文***

```sh
taiga sprint list --state open
taiga sprint view sprint-27
taiga sprint create --name "Sprint 27" --start 2026-09-01 --finish 2026-09-14
taiga sprint edit sprint-27 --finish 2026-09-16
taiga sprint close sprint-27
taiga sprint reopen sprint-27
taiga sprint delete sprint-27 --yes
```

- 日期一律使用 `YYYY-MM-DD`。
- `sprint` 也可以寫成 `milestone`。
- `--state` 接受 `open`、`closed` 與 `all`。
- 非互動刪除必須提供 `--yes`。

把工作項目移進或移出 Sprint 的方式見 [Work Items](Work-Items-zh-TW)；Sprint 燃盡圖見
[Search, Timeline and Stats](Search-Timeline-and-Stats-zh-TW)。
