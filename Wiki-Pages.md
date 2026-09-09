# Wiki Pages

***English** · [繁體中文](Wiki-Pages-zh-TW)*

## Wiki pages

```sh
taiga wiki list
taiga wiki view api-guide
taiga wiki create --slug api-guide --body-file guide.md
printf '%s\n' '# Updated guide' | taiga wiki edit api-guide --body-file -
taiga wiki watch api-guide
taiga wiki unwatch api-guide
taiga wiki history api-guide --type activity
taiga wiki delete api-guide --yes
```

A wiki identifier can be a bare slug, a `project#slug` pair, or a Taiga wiki URL.

`--body-file` takes a file path, or `-` to read from stdin, which makes it easy to pipe Markdown in
from another tool. Editing uses optimistic concurrency control, and deleting requires `--yes` when
non-interactive.

## Navigation links

```sh
taiga wiki-link list
taiga wiki-link create --title "API Guide"
taiga wiki-link edit api-guide --title "Public API Guide"
taiga wiki-link delete api-guide --yes
```

Taiga derives an immutable `href` from the title, so changing the title later does not change the
href. When permissions allow, creating a link also creates the corresponding wiki page.

**Deleting a link does not delete the page** — the content remains, it is simply removed from the
side navigation. To delete the content itself, use `wiki delete`.
