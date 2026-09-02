# Authentication and Profiles

***English** · [繁體中文](Authentication-and-Profiles-zh-TW)*

## Interactive login

Prompts for a username and a password that is not echoed, then stores the token in the operating
system keyring:

```sh
aihki auth login \
  --host https://taiga.example.com/taiga/ \
  --profile company
```

`--host` points at the Taiga **frontend**. The CLI reads its `conf.json` to discover the real API
base URL, so sites deployed under a subpath such as `/taiga/` are found automatically. If you already
know the API URL, pass `--api-url` instead; the two flags are mutually exclusive.

Interactive login requires a TTY. In CI or any non-interactive environment, use token login.

## Logging in with an existing token

```sh
printf '%s\n' "$TOKEN" |
  aihki auth login \
    --api-url https://taiga.example.com/taiga/api/v1/ \
    --profile company \
    --with-token
```

The CLI calls `users/me` with the token to validate it before writing it to the keyring. SSO and LDAP
sites have no generic interactive login flow, but as long as the site permits it you can import an
existing token this way.

## Status and logout

```sh
aihki auth status
aihki auth status --json
aihki auth logout
```

`logout` removes only the keyring entry for the current profile. The API URL and default project in
the config file are left alone.

## Token resolution order

1. The `AIHKI_TOKEN` environment variable
2. The keyring entry for `profile|api_url`

The keyring key includes both the profile and the API URL, so pointing one profile at a different
site never reuses the old token. Tokens are never written to the config file.

## Profiles

The config file lives in the operating system's user config directory:

```toml
current_profile = "company"

[profiles.company]
api_url = "https://taiga.example.com/taiga/api/v1/"
project = "example-project"
```

```sh
aihki config list
aihki config list --json
aihki config set profile company
aihki config set api-url https://taiga.example.com/taiga/api/v1/
aihki config set project example-project
```

Profile names accept letters, digits, and `-`, `_`, `.` only.

## Setting resolution order

```text
command flag
→ AIHKI_PROFILE / AIHKI_API_URL / AIHKI_PROJECT / AIHKI_TOKEN
→ Git-local aihki.profile / aihki.project
→ current profile
→ safe defaults
```

## Pinning to one Git repository

Scope a profile and project to the current repository:

```sh
aihki project use example-project --local
aihki config set project example-project --local
aihki config list --local
```

These values are written to `taiga.profile` and `taiga.project` in `.git/config`. They are local
repository settings, so they are never committed and never affect other directories. Outside a Git
repository, `--local` fails with a clear error rather than silently doing nothing.
