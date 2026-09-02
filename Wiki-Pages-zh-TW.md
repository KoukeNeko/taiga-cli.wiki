# Wiki Pages

*[English](Wiki-Pages) · **繁體中文***

## Wiki page

```sh
aihki wiki list
aihki wiki view api-guide
aihki wiki create --slug api-guide --body-file guide.md
printf '%s\n' '# Updated guide' | aihki wiki edit api-guide --body-file -
aihki wiki watch api-guide
aihki wiki unwatch api-guide
aihki wiki history api-guide --type activity
aihki wiki delete api-guide --yes
```

Wiki identifier 支援裸 slug、`project#slug` 與 Taiga 的 Wiki 網址。

`--body-file` 接受檔案路徑，或用 `-` 從 stdin 讀取，適合把 Markdown 從其他工具管線送進來。編輯使用
樂觀鎖；非互動刪除必須提供 `--yes`。

## Navigation link

```sh
aihki wiki-link list
aihki wiki-link create --title "API Guide"
aihki wiki-link edit api-guide --title "Public API Guide"
aihki wiki-link delete api-guide --yes
```

Taiga 由 title 產生 immutable 的 `href`，之後改 title 不會改變 href。建立 link 時，在權限允許的情況下
Taiga 也會一併建立對應的 Wiki page。

**刪除 link 不會刪除 page** —— 頁面內容仍在，只是從側邊導覽移除。要真正刪除內容請用 `wiki delete`。
