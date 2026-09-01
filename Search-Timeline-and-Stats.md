# Search, Timeline and Stats

***English** · [繁體中文](Search-Timeline-and-Stats-zh-TW)*

## Search

```sh
taiga search "token refresh"
taiga search "login" --type issue
taiga search "API tests" --type task --json --fields kind,ref,subject
```

Search covers the currently selected project across epics, stories, tasks, issues, and wiki pages.
The Taiga server returns at most 150 results per request; this is a server-side limit, and the CLI
does not paginate around it.

## Timeline

```sh
taiga timeline
taiga timeline --only-relevant=false --page 2 --limit 50
```

Uses the currently selected project and excludes low-signal change and delete events by default;
`--only-relevant=false` shows the complete event stream.

Output normalizes Taiga's raw events into a fixed shape — resource, action, ref or slug, subject,
user, comment, and changes — so events from different resource types can be processed with one set of
fields.

## Stats

```sh
taiga stats project
taiga stats issues example-project
taiga stats members
taiga stats sprint sprint-27
taiga stats discover
taiga stats system
```

| Command | Contents |
| --- | --- |
| `stats project` | Backlog and velocity |
| `stats issues` | Issue trends |
| `stats members` | Member contributions |
| `stats sprint` | Sprint burndown |
| `stats discover` | Count of publicly discoverable projects |
| `stats system` | Site-wide statistics |

`stats project|issues|members` can omit the project slug and use the currently selected project;
`stats sprint` also resolves the sprint name against the current project.

`stats system` exists only when a site administrator has enabled Taiga's `STATS_ENABLED`. A standard
deployment without it reports `not_found` — that is expected behaviour, not a CLI fault.
