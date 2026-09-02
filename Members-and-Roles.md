# Members and Roles

***English** · [繁體中文](Members-and-Roles-zh-TW)*

## Roles

```sh
aihki role list
aihki role create --name Reviewer --computable=false
aihki role edit reviewer --permission view_us --permission comment_us
aihki role delete reviewer --move-to ux --yes
```

`--permission` may be repeated. It **replaces** the role's permission set rather than adding to it.
`--computable` controls whether the role counts towards story point totals.

Deleting a role that still has members requires an explicit `--move-to`; Taiga moves the members to
the target role before deleting.

## Members

```sh
aihki member list
aihki member add alice@example.com --role reviewer
aihki member edit alice@example.com --role ux --admin=false
aihki member remove alice@example.com --yes
```

`member add` accepts an existing username or email. For an email that does not exist on the site,
Taiga creates an invitation instead.

Taiga protects the project owner and the last active admin. The CLI does not try to work around those
rules — it surfaces the server's `forbidden` or validation response directly.
