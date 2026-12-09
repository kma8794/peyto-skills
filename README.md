# peyto-skills

My personal Claude Code skills for writing Java and working with coding agents. I keep them in one marketplace so I can use the same preferences across projects, computers, and VMs. Codex is also supported.

## Claude Code

Add the marketplace once per machine. Install at user scope to use the plugin across projects.

```sh
claude plugin marketplace add kma8794/peyto-skills
claude plugin install peyto-agent-rules@peyto-skills --scope user
```

Open `/plugin` in Claude Code and go to **Marketplaces → peyto-skills**. Turn on **Auto-update** for background updates, or choose **Update marketplace** to refresh the catalog and update your installed Peyto plugins at once. Use `/reload-plugins` to apply an update in the current session.

To update from a shell:

```sh
claude plugin marketplace update peyto-skills
claude plugin update peyto-agent-rules@peyto-skills
```

## Codex

```sh
codex plugin marketplace add kma8794/peyto-skills
```

Choose **peyto-skills** in the desktop Plugins Directory and install the plugins you want. To refresh the catalog, run `codex plugin marketplace upgrade peyto-skills`.

## Plugins

### peyto-agent-rules

- [`/peyto-agent-rules:confirm-request`](plugins/peyto-agent-rules/commands/confirm-request.md) — Run the command without arguments to have Claude restate your most recent request and wait for confirmation.
- [Communication rules](plugins/peyto-agent-rules/style/communication.md) — The plugin loads these preferences at session start. In Codex, review and trust the plugin hook in **Settings → Hooks** or with `/hooks` in the CLI.
- [`/peyto-agent-rules:explain`](plugins/peyto-agent-rules/commands/explain.md) — Get a plain-language explanation of the issues already raised.
- [`/peyto-agent-rules:create-artifact`](plugins/peyto-agent-rules/commands/create-artifact.md) — Turn a discussion into a short, standalone artifact.

## In development

- [peyto-java](dev/peyto-java) — Java coding preferences focused on readability and minimal, meaningful comments.
- [peyto-manual-code](dev/peyto-manual-code) — Work through PR review comments interactively, tracking explanations, decisions, and fixes in a persistent work log.

To try either plugin for one Claude Code session, run `claude --plugin-dir ./dev/peyto-java` or `claude --plugin-dir ./dev/peyto-manual-code` from this checkout.
