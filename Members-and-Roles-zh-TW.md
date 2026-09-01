# Members and Roles

*[English](Members-and-Roles) · **繁體中文***

## Role

```sh
taiga role list
taiga role create --name Reviewer --computable=false
taiga role edit reviewer --permission view_us --permission comment_us
taiga role delete reviewer --move-to ux --yes
```

`--permission` 可重複指定，會**取代**該 role 既有的權限集合而不是累加。`--computable` 決定該 role 是否
納入 story point 計算。

刪除仍有成員的 role 必須明確提供 `--move-to`，Taiga 會先把成員搬到目標 role 再刪除。

## Member

```sh
taiga member list
taiga member add alice@example.com --role reviewer
taiga member edit alice@example.com --role ux --admin=false
taiga member remove alice@example.com --yes
```

`member add` 可以加入既有的 username 或 email；對於站台上不存在的 email，Taiga 會建立 invitation。

Taiga 會保護專案 owner 與最後一位 active admin，CLI 不會嘗試繞過這些限制 —— 遇到時會直接把 server 的
`forbidden` 或 validation 回應呈現出來。
