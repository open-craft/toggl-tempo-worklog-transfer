# Toggl to Jira timelog transfer

This is a little script that helps add Toggl timelogs to Jira.
My workflow is this: I use the description field as normally and add the ticket number on the tags (because they are easy to add).
Additionaly, I add a DD or FF flag to signal when work was done for those roles, but I'm not using that yet.

## How to use
1. Install the prerequisites:
   - [uv](https://docs.astral.sh/uv/), e.g. `brew install uv`
   - [Varlock](https://varlock.dev/), e.g. `brew install dmno-dev/tap/varlock`
   - Optional, to pull secrets from 1Password: the [1Password CLI](https://developer.1password.com/docs/cli/)
     (`brew install 1password-cli`) with "Integrate with 1Password CLI" enabled in the desktop app
     (or set `OP_TOKEN` to a service account token instead).

2. Install Python 3.13 and the dependencies into `.venv`:
```
uv sync
```

3. Configure your settings. The variables are declared in [`.env.schema`](.env.schema), which is committed.
   Put your values in `.env.local` (gitignored), either as literals or as references to where the
   secret lives, so that no secrets are stored on disk:
```
cp .env.local.example .env.local
```
```
JIRA_URL=https://jira.example.com
JIRA_USER=myusername
TOGGL_TOKEN=op(op://Private/Toggl/api-token)
JIRA_PASSWORD=op(op://Private/Jira/password)
# Optional: sent as an X-Api-Key header on every Jira request, for a proxy that sits in front of Jira
JIRA_PROXY_API_KEY=op("op://Private/Jira proxy/api-key")
```
   Besides 1Password's `op(...)`, you can use `keychain("service-name")` for the macOS Keychain,
   ``exec(`some-cli get secret`)`` for any other tool, or one of the other
   [Varlock plugins](https://varlock.dev/plugins/) (Bitwarden, Proton Pass, pass, ...).
   You'll need to get your Toggl API token from the account settings.
   Add `JIRA_URL` without a trailing slash.

   Check that everything resolves (secrets are redacted in the output):
```
varlock load
```

4. Run it:
```
varlock run -- uv run sync_timelogs.py -v
```
   The first time, pass a start date with `-s YYYY-MM-DD`; after that it continues from the last sync.
   Use `-n` for a dry run, `-d` to distribute untagged time across tickets, and `-h` for all options.

## Warning
This is still on early work, so if it hits any error, it'll probably stop.
Make sure you check you timelogs for the correct format before syncing.

## Contributors
Thanks for everyone who contributed with this and helped make it better!

- @viadanna
- @xitij2000 
- @nizarmah
- @Agrendalath
- @0x29a
