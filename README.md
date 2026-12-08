# Toggl to Jira timelog transfer

This is a little script that helps add Toggl timelogs to Jira.
My workflow is this: I use the description field as normally and add the ticket number on the tags (because they are easy to add).
Additionaly, I add a DD or FF flag to signal when work was done for those roles, but I'm not using that yet.

## How to use
1. Install the prerequisites:
   - [uv](https://docs.astral.sh/uv/), e.g. `brew install uv`
   - [Varlock](https://varlock.dev/), e.g. `brew install dmno-dev/tap/varlock`

2. Install Python 3.13 and the dependencies into `.venv`:
```
uv sync
```

3. Configure your settings. The variables are declared in [`.env.schema`](.env.schema), which is committed.
   Your values go in `.env.local` (gitignored). Put the non-secret ones in directly, and store the
   secrets in the macOS Keychain so they never sit in a file:
```
cp .env.local.example .env.local      # then set JIRA_URL and JIRA_USER, and delete the example secret lines
varlock keychain set TOGGL_TOKEN --write-to .env.local
varlock keychain set JIRA_PASSWORD --write-to .env.local
varlock keychain set JIRA_PROXY_API_KEY --write-to .env.local   # optional, for a proxy in front of Jira
```
   Each command asks for the secret, saves it in your Keychain and adds a `keychain(...)` reference
   to `.env.local`. Varlock can only read the Keychain items stored for it. Reading them needs a
   Touch ID approval per terminal, which stays valid until you lock the screen, sleep the Mac, run
   `varlock lock`, or don't use Varlock for 30 minutes. macOS skips the prompt if you unlocked the
   Mac with Touch ID in the last 5 minutes. To require Touch ID on every run, use
   `varlock run -- uv run sync_timelogs.py; varlock lock`.
   You'll need to get your Toggl API token from the account settings.
   Add `JIRA_URL` without a trailing slash.

   Other sources work too, such as ``exec(`pass show jira`)`` or one of the other
   [Varlock plugins](https://varlock.dev/plugins/). `.env.local.example` also shows how to use
   1Password, but that's not recommended: approving its desktop app prompt gives the terminal full
   access to your whole 1Password account, not just these items.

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
