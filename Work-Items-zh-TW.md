# Work Items

*[English](Work-Items) · **繁體中文***

涵蓋 Epic、User Story、Task 與 Issue，以及四者共用的 watch、vote、history 與 comment 操作。

## 指定工作項目

`epic`、`story`、`task`、`issue` 的位置參數都接受三種寫法：

```text
42
example-project#42
https://taiga.example.com/taiga/project/example-project/issue/42
```

裸 ref 會套用目前選定的專案；`project#ref` 與網址則可以跨專案操作，不必先切換專案。

## Issue

```sh
aihki issue list
aihki issue view 42
aihki issue create --subject "Fix token refresh" --type Bug
aihki issue edit 42 --status "In progress"
aihki issue assign 42 --to alice
aihki issue comment 42 --body "Ready for verification"
aihki issue close 42 --status Closed
aihki issue delete 42 --yes
```

Status、priority、severity 與 type 都用名稱指定，CLI 會解析成 ID；名稱找不到或對應到多筆時會分別回報
`unknown_status` 與 `ambiguous_status`，不會猜測。

`close` 在專案只有一個 closed status 時可以省略 `--status`；有多個時，互動模式會列出選項詢問，
非互動模式則要求明確指定。

## User Story

```sh
aihki story list --sprint backlog
aihki story view 51
aihki story create --subject "Add refresh-token rotation"
aihki story edit 51 --status "In progress"
aihki story assign 51 --to alice --to bob
aihki story move 51 --sprint sprint-27
aihki story comment 51 --body "Ready for review"
aihki story close 51 --status Closed
```

`story` 也可以寫成 `userstory` 或 `us`。Story 支援多位 assignee，`--to` 可重複指定。
`story move --sprint backlog` 會把 Story 移回 backlog。

## Task

```sh
aihki task list --story 51
aihki task view 72
aihki task create --story 51 --subject "Add API tests"
aihki task edit 72 --status "In progress"
aihki task assign 72 --to alice
aihki task unassign 72
aihki task comment 72 --body "Tests added"
aihki task done 72 --status Closed
aihki task reopen 72 --status New
aihki task move 72 --story 51
aihki task move 72 --sprint sprint-27
aihki task move 72 --sprint backlog
```

Task 不一定要屬於某個 Story。指定 `--story` 時，Task 會自動繼承該 Story 的 Sprint；
`--sprint backlog` 會同時解除 parent Story 與 Sprint 的關聯。

## Epic

```sh
aihki epic list
aihki epic view 8
aihki epic create --subject "Unify authentication"
aihki epic edit 8 --status "In progress" --assignee alice
aihki epic link 8 --story mobile-app#42
aihki epic stories 8
aihki epic unlink 8 --story mobile-app#42
aihki epic watch 8
aihki epic history 8 --type activity
aihki epic close 8
aihki epic delete 8 --yes
```

Epic 與 Story 是**多對多**關聯。`link` 與 `unlink` 接受其他專案的 Story ref 或網址，不會把 Story 當成
Epic 的單一 parent，也不會影響 Story 既有的其他 Epic 關聯。

## 樂觀鎖與 `--base-version`

所有編輯類指令都會先讀取目前的 `version` 再送出 PATCH。Taiga 是**逐欄位**比對這個版本，因此有兩種結果：

- 期間有人改的是**不同欄位**：兩邊的編輯都會生效，版本號會越過你的基準。沒有東西遺失。
- 期間有人改的是**同一個欄位**：寫入被拒絕，CLI 回報 `occ_conflict` 並以 exit code 6 結束，對方的值保留。

所以這個保證不是整筆記錄的鎖，而是「你不會默默覆寫別人剛設好的欄位」。
[自動化實例](Automation-Recipes-zh-TW) 有對真實伺服器跑出來的兩種結果。

需要自行掌控時，可以用 `--base-version` 明確指定要以哪個版本為基礎：

```sh
aihki issue edit 42 --subject "New subject" --base-version 7
```

## Watch、vote 與 participants

```sh
aihki issue watch 42
aihki issue unwatch 42
aihki issue watchers 42
aihki issue vote 42
aihki issue unvote 42
aihki issue voters 42
```

- watch／unwatch 與 watcher list 支援 issue、story、task、epic、wiki。
- vote／unvote 與 voter list 支援 issue、story、task、epic（wiki 沒有 voters）。

## History

```sh
aihki issue history 42
aihki issue history 42 --type comment
aihki story history 51 --type activity
aihki task history 72 --page 2 --limit 20
```

`--type` 接受 `all`、`activity` 與 `comment`。

## Comment 的編輯與復原

```sh
aihki comment edit issue 42 <history-id> --body "Corrected comment"
aihki comment delete issue 42 <history-id> --yes
aihki comment undelete issue 42 <history-id>
aihki comment versions issue 42 <history-id>
```

Comment 以 history entry ID 定位，可以從 `history --type comment` 取得。每次 mutation 之後，CLI 會回讀該
entry 確認結果（比對 `edit_comment_date` 或 `delete_comment_date`）；若無法確認，回報 `ambiguous_commit`
而不是假設成功。
