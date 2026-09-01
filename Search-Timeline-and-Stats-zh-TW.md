# Search, Timeline and Stats

*[English](Search-Timeline-and-Stats) · **繁體中文***

## Search

```sh
taiga search "token refresh"
taiga search "login" --type issue
taiga search "API tests" --type task --json --fields kind,ref,subject
```

搜尋範圍是目前選定的專案，涵蓋 epic、story、task、issue 與 wiki。Taiga server 每次最多回傳 150 筆，
這是 server 端的限制，CLI 不會自行分頁補齊。

## Timeline

```sh
taiga timeline
taiga timeline --only-relevant=false --page 2 --limit 50
```

使用目前選定的專案，預設排除低訊號的 change 與 delete 事件；`--only-relevant=false` 可看到完整事件流。

輸出會把 Taiga 的原始 event 正規化為固定欄位：resource、action、ref 或 slug、subject、user、comment
與 changes，因此不同資源類型的事件可以用同一套欄位處理。

## Stats

```sh
taiga stats project
taiga stats issues example-project
taiga stats members
taiga stats sprint sprint-27
taiga stats discover
taiga stats system
```

| 指令 | 內容 |
| --- | --- |
| `stats project` | Backlog 與 velocity |
| `stats issues` | Issue 趨勢 |
| `stats members` | 成員貢獻 |
| `stats sprint` | Sprint 燃盡圖 |
| `stats discover` | 公開可探索的專案數量 |
| `stats system` | 站台層級統計 |

`stats project|issues|members` 可以省略 project slug，改用目前選定的專案；`stats sprint` 也以目前專案
解析 Sprint 名稱。

`stats system` 只有在站台管理者啟用 Taiga 的 `STATS_ENABLED` 時才存在。未啟用的標準部署會回報
`not_found` —— 這是預期行為，不是 CLI 的錯誤。
