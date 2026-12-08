# Testing the plugin locally

Use these steps to test install, update and the `mr` download. The test does not change your normal Claude Code setup.

## 1. Make a separate config

Use a new `CLAUDE_CONFIG_DIR` for each command in the test.

```bash
T=/tmp/plugin-test
mkdir -p $T/config $T/work && cd $T/work
export CLAUDE_CONFIG_DIR=$T/config
```

## 2. Install an old plugin version

Use the GitHub marketplace. A local directory marketplace runs the plugin from that directory, so it does not test updates.

```bash
claude plugin marketplace add holmconsulting-dk/claude-multiregnskab
M=$T/config/plugins/marketplaces/holmconsulting-dk-claude-multiregnskab
git -C $M fetch origin tag v1.3.0
git -C $M reset --hard v1.3.0
claude plugin install multiregnskab@holmconsulting-dk-claude-multiregnskab
```

Fetch the tag first. The marketplace clone has no tags after `claude plugin marketplace update`.

## 3. Start a session and log in

```bash
claude --debug-file $T/debug.log
```

Log in to Claude when the session asks. The session-start hook writes to the debug log:

```bash
grep 'SessionStart:startup' $T/debug.log
```

## 4. Test auto-update

1. In the session, run `/plugin`. Go to **Marketplaces**, select the marketplace, and select **Turn on auto-update**.
2. Start a new session and send one message.
3. Wait up to 10 minutes. Auto-update starts only after the first message.
4. Look for these lines:

```bash
grep 'Plugin autoupdate' $T/debug.log
ls $T/config/plugins/cache/holmconsulting-dk-claude-multiregnskab/multiregnskab/
```

The session shows `Plugin updated: multiregnskab · Run /reload-plugins to apply`. The next session start downloads the new `mr`.

## 5. Test a manual update

```bash
claude plugin marketplace update holmconsulting-dk-claude-multiregnskab
claude plugin update multiregnskab@holmconsulting-dk-claude-multiregnskab
```

Start a new session. Make sure that the hook downloads the new `mr`.

## 6. Test `install-mr.sh` only

```bash
R=/tmp/hooktest && mkdir -p $R/bin $R/scripts
cp scripts/install-mr.sh $R/scripts/
CLAUDE_PLUGIN_ROOT=$R bash $R/scripts/install-mr.sh   # downloads mr
CLAUDE_PLUGIN_ROOT=$R bash $R/scripts/install-mr.sh   # must not download
```

## 7. Clean up

1. Exit all test sessions. Close the terminal tabs.
2. Remove the login from the macOS keychain. The item name has the first 8 characters of the SHA-256 of the config path:

```bash
H=$(printf '%s' "$T/config" | shasum -a 256 | cut -c1-8)
security delete-generic-password -s "Claude Code-credentials-$H"
```

3. Remove the folders: `rm -rf $T /tmp/hooktest`.

## Findings (2026-12-08)

- Auto-update is off by default for this marketplace. `marketplace.json` cannot turn it on.
- With auto-update on, the update came approximately 10 minutes after the first message.
- Before plugin 1.4.1, `install-mr.sh` downloaded `mr` at each session start because of a version compare error.
