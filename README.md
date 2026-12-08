# multiregnskab — Claude Code plugin

A Claude Code plugin for working with [multiregnskab.dk](https://www.multiregnskab.dk) directly from your Claude session.

This plugin relies on the [cli-multiregnskab](https://github.com/holmconsulting-dk/cli-multiregnskab) command line tool, which is downloaded automatically on first use.

## Prerequisites

- [Claude Code](https://claude.ai/code) installed

## Installation

Run these commands in your terminal:

```bash
claude plugin marketplace add holmconsulting-dk/claude-multiregnskab
claude plugin install multiregnskab@holmconsulting-dk-claude-multiregnskab
claude
```

Starting a session with `claude` triggers the download of the `mr` CLI binary. If you are not logged in to multiregnskab.dk you will be told at this point.

## First-time setup

Log in to your multiregnskab.dk account. Run this directly in your terminal — it is interactive and cannot be run through Claude:

```
mr user login
```

You only need to do this once. The token is stored locally and refreshed automatically.

## Usage

```
/multiregnskab:multiregnskab
```

Then describe what you want in plain language — in Danish or English. Examples:

> Opret privatkunden Hans Andersen, Markvejen 20, 8000 Århus, med 14 dages kredit

> Opret en faktura til Hans Andersen, han har købt 25 konsulenttimer

## Updating

Auto-update is off by default for this marketplace. Turn it on once:

1. In a Claude Code session, run `/plugin`.
2. Go to the **Marketplaces** tab and select `holmconsulting-dk-claude-multiregnskab`.
3. Select **Turn on auto-update**.

With auto-update on, Claude Code checks for a new version after the first message of a session (with a delay of up to ten minutes). When it updates the plugin, it shows `Plugin updated: multiregnskab · Run /reload-plugins to apply`. Run `/reload-plugins` or start a new session. The new `mr` binary is downloaded at the next session start.

To update manually instead:

```bash
claude plugin marketplace update holmconsulting-dk-claude-multiregnskab
claude plugin update multiregnskab@holmconsulting-dk-claude-multiregnskab
```

Then restart Claude Code to download the updated `mr` binary.

## Developing

Clone the repository:

```bash
git clone https://github.com/holmconsulting-dk/claude-multiregnskab.git
cd claude-multiregnskab
```

Start Claude Code pointing at your local copy:

```bash
claude --plugin-dir /path/to/claude-multiregnskab
```

Changes to skills and scripts take effect on the next session start — restart Claude Code after making changes.

To test install, update and the `mr` download, see [TESTING.md](TESTING.md).

## License

[AGPL-3.0](LICENSE)
