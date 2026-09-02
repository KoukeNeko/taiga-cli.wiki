# Wiki Pages

***English** · [繁體中文](Wiki-Pages-zh-TW)*

## Wiki pages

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

A wiki identifier can be a bare slug, a `project#slug` pair, or a Taiga wiki URL.

`--body-file` takes a file path, or `-` to read from stdin, which makes it easy to pipe Markdown in
from another tool. Editing uses optimistic concurrency control, and deleting requires `--yes` when
non-interactive.

## Navigation links

```sh
aihki wiki-link list
aihki wiki-link create --title "API Guide"
aihki wiki-link edit api-guide --title "Public API Guide"
aihki wiki-link delete api-guide --yes
```

Taiga derives an immutable `href` from the title, so changing the title later does not change the
href. When permissions allow, creating a link also creates the corresponding wiki page.

**Deleting a link does not delete the page** — the content remains, it is simply removed from the
side navigation. To delete the content itself, use `wiki delete`.
