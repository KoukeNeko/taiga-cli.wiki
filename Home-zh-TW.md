# Taiga CLI 使用手冊

*[English](Home) · **繁體中文***

以 Go 實作的 [Taiga 6](https://taiga.io/) 獨立命令列客戶端，與 Taiga 專案並無隸屬關係。本手冊是完整的指令參考；專案概觀、設計原則與
建置方式見 [README](https://github.com/KoukeNeko/taiga-cli)。

## 從這裡開始

| 頁面 | 內容 |
| --- | --- |
| [Installation](Installation-zh-TW) | 建置、安裝、升級與 checksum 驗證 |
| [Authentication and Profiles](Authentication-and-Profiles-zh-TW) | 登入、token 來源、多 profile 與 Git-local 綁定 |
| [JSON Contract](JSON-Contract-zh-TW) | `--json`、`--fields`、exit code、schema descriptor 與 dry run |

## 指令參考

| 頁面 | 涵蓋指令 |
| --- | --- |
| [Projects](Projects-zh-TW) | `project`、`csv` |
| [Members and Roles](Members-and-Roles-zh-TW) | `member`、`role` |
| [Work Items](Work-Items-zh-TW) | `epic`、`story`、`task`、`issue`、`comment` |
| [Sprints](Sprints-zh-TW) | `sprint` |
| [Wiki Pages](Wiki-Pages-zh-TW) | `wiki`、`wiki-link` |
| [Attachments](Attachments-zh-TW) | `attachment` |
| [Metadata and Custom Fields](Metadata-and-Custom-Fields-zh-TW) | `metadata`、`custom-field`、`due-date`、`swimlane`、`tag` |
| [Search, Timeline and Stats](Search-Timeline-and-Stats-zh-TW) | `search`、`timeline`、`stats` |
| [Batch Operations](Batch-Operations-zh-TW) | `batch` |
| [自動化實例](Automation-Recipes-zh-TW) | CI、shell 與 agent 的可執行範例 |
| [其他選擇](Alternatives-zh-TW) | curl、其他 Taiga CLI、MCP，以及不該用它的時候 |
| [Webhooks](Webhooks-zh-TW) | `webhook` |
| [Account and Integrations](Account-and-Integrations-zh-TW) | `notification`、`application`、`storage`、`integration` |

## 運維

| 頁面 | 內容 |
| --- | --- |
| [Shell Completion](Shell-Completion-zh-TW) | 四種 shell 的補全與 metadata 快取 |
| [Diagnostics](Diagnostics-zh-TW) | `doctor` 與可分享的診斷包 |
| [Security Model](Security-Model-zh-TW) | 重試、OCC、secret 處理與破壞性操作的界線 |
| [Development and Testing](Development-and-Testing-zh-TW) | 單元測試、Docker E2E 與 release packaging |

## 共通約定

- 工作項目可用裸 ref、`project#ref` 或 Taiga 網址指定。
- 需要專案的指令會依序使用 `--project`、`TAIGA_PROJECT`、Git-local 設定、profile 預設值。
- 破壞性操作在非互動模式下必須提供 `--yes`。
- 支援寫入的指令幾乎都提供 `--dry-run`，它會解析與驗證但不送出任何寫入請求。
