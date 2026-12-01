# Genesis — the CoSpace development space

This outer repository owns the Genesis team and runbook. The `cospace/`, `cospace-mas/`, and `cospace-kb/` directories are separate component checkouts used by the same space. Changes in a component checkout belong in that checkout's Git history; a Genesis task branch versions what this outer repository tracks.

## First live conversation

Run these commands from this outer directory. The dedicated node state is outside the workspace; keep using the same `COSPACE_HOME` for Genesis.

```sh
export COSPACE_HOME="$HOME/.local/state/cospace-genesis"
```

On a new machine, once all three component checkouts are present and dependencies are installed, register this root once:

```sh
bun cospace/src/cli.ts node init
bun cospace/src/cli.ts space add genesis "$PWD" --tasks
bun cospace/src/cli.ts publish manager genesis manager
```

Start the gateway in one terminal and leave it running:

```sh
bun cospace/src/cli.ts node start 127.0.0.1 17432
```

In a second terminal at the root, export the same `COSPACE_HOME`, then log in to OpenCode **inside the Genesis runtime**. The standalone MAS `dev` service has a different provider volume. The Genesis catalog selects `openai/gpt-5.6-luna`; use a provider account approved for that model. If the account does not support it, agree on a model before changing the team configuration.

```sh
bun cospace/src/cli.ts space auth genesis
MAS_TOKEN="$(bun cospace/src/cli.ts space token genesis)" \
  bun cospace-mas/src/tui.ts --url http://127.0.0.1:17432/spaces/genesis/manager/chat
```

Wait for **Ready**, then type:

> Hi Genesis. Please read your space's home page, cite its slug, and tell me in two sentences what you can help me with. This is just an introduction; don't create a task or edit anything.

Ask a follow-up that depends on the reply, such as “Which part of that came from the home page?” A successful milestone has two visible assistant replies in one TUI session, with the first grounded in the Genesis KB.

If the TUI connects but delivers no text, record the displayed status/error and check `bun cospace/src/cli.ts space logs genesis`. **Ready** confirms that the manager session opened; it does not prove that the configured model can answer. If `/ask` and WebSocket both fail, check the Genesis runtime's provider login and model entitlement; if `/ask` works but the TUI does not, focus on streaming, input, and rendering. `/auth` in the TUI is for the standalone MAS Compose service: use `space auth genesis` for this gateway.
