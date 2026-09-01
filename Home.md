# Taiga CLI 使用手冊

以 Go 實作的 [Taiga 6](https://taiga.io/) 命令列工具。本手冊是完整的指令參考；專案概觀、設計原則與
建置方式見 [README](https://github.com/KoukeNeko/Taiga-CLI)。

## 從這裡開始

| 頁面 | 內容 |
| --- | --- |
| [Installation](Installation) | 建置、安裝、升級與 checksum 驗證 |
| [Authentication and Profiles](Authentication-and-Profiles) | 登入、token 來源、多 profile 與 Git-local 綁定 |
| [JSON Contract](JSON-Contract) | `--json`、`--fields`、exit code、schema descriptor 與 dry run |

## 指令參考

| 頁面 | 涵蓋指令 |
| --- | --- |
| [Projects](Projects) | `project`、`csv` |
| [Members and Roles](Members-and-Roles) | `member`、`role` |
| [Work Items](Work-Items) | `epic`、`story`、`task`、`issue`、`comment` |
| [Sprints](Sprints) | `sprint` |
| [Wiki Pages](Wiki-Pages) | `wiki`、`wiki-link` |
| [Attachments](Attachments) | `attachment` |
| [Metadata and Custom Fields](Metadata-and-Custom-Fields) | `metadata`、`custom-field`、`due-date`、`swimlane`、`tag` |
| [Search, Timeline and Stats](Search-Timeline-and-Stats) | `search`、`timeline`、`stats` |
| [Batch Operations](Batch-Operations) | `batch` |
| [Webhooks](Webhooks) | `webhook` |
| [Account and Integrations](Account-and-Integrations) | `notification`、`application`、`storage`、`integration` |

## 運維

| 頁面 | 內容 |
| --- | --- |
| [Shell Completion](Shell-Completion) | 四種 shell 的補全與 metadata 快取 |
| [Diagnostics](Diagnostics) | `doctor` 與可分享的診斷包 |
| [Security Model](Security-Model) | 重試、OCC、secret 處理與破壞性操作的界線 |
| [Development and Testing](Development-and-Testing) | 單元測試、Docker E2E 與 release packaging |

## 共通約定

- 工作項目可用裸 ref、`project#ref` 或 Taiga 網址指定。
- 需要專案的指令會依序使用 `--project`、`TAIGA_PROJECT`、Git-local 設定、profile 預設值。
- 破壞性操作在非互動模式下必須提供 `--yes`。
- 支援寫入的指令幾乎都提供 `--dry-run`，它會解析與驗證但不送出任何寫入請求。
