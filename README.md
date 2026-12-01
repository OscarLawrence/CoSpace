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

## Reload Genesis after code updates

From this outer root, use the same `COSPACE_HOME` as above. Before upgrading an existing deployment, back up the private node state (including activation records and release snapshots), the outer Git repository (including `refs/cospace/`), and the matching TerminusDB volume. For scoped database credentials, existing layouts, and upgrade precautions, see the [CoSpace KB runbook](cospace-kb/README.md#terminusdb-provisioning-and-existing-volumes).

Stop the foreground gateway with Ctrl+C, then restart the stack to pick up updated launcher, MAS, and KB code:

```sh
bun cospace/src/cli.ts node down
bun cospace/src/cli.ts node start 127.0.0.1 17432
```

`node down` preserves volumes. Keep the existing registration and state; reconnect using the TUI command above once the gateway is ready.

## Give someone read-only Genesis KB access

Issue a separate bearer credential instead of sharing the manager token:

```sh
bun cospace/src/cli.ts space collaborator add genesis alice
bun cospace/src/cli.ts space collaborator list genesis
```

The first command prints the credential once. Restart the node before using it. It grants only `GET /spaces/genesis/knowledge/pages/:slug` and `GET /spaces/genesis/knowledge/search?q=...`, including `pages/home`. It is not a TUI login. To remove the grant, run `bun cospace/src/cli.ts space collaborator revoke genesis alice` and restart the node; the old gateway honors its startup configuration until it stops. The gateway and its loopback KB backend assume a trusted local host.

## Copack: packages inside a space

Copack describes the packages that make up a space. A space can have zero, one, or many packages. The next milestone is to declare membership in `.space/space.yaml` and give each member directory its own `copack.json`. A package can live in a separate Git checkout: `cospace-mas/` is the first planned example for Genesis.

For a JavaScript package, `copack.json` will extend the adjacent `package.json`. The native manifest stays authoritative for package identity, version, dependencies, and scripts; Copack adds declarations for what the package contributes to the space, such as artifacts, services, or tools. A custom package can declare its own identity and contributions without a native manifest. Membership lets Genesis inventory packages before anything is built or published. Publication is a separate choice about which outputs or service endpoints to expose.

This is the target structure, not the current configuration format. The existing inspector and release command read only the root `copack.json`; the demos below exercise that compatibility path. The next implementation should let Genesis list a JS-backed `cospace-mas` package and one custom package before either is published.

## Copack demo: review and activate the inspector

The Copack slice is implemented; the live Genesis TUI run and publication check below are still to be performed. Use the existing task-enabled Genesis registration and [reload after code updates](#reload-genesis-after-code-updates) first. Keep outer `main` clean. The demo [`copack.json`](copack.json) can be read even if untracked because inspection and release use the workspace filesystem. For a reproducible run, land the outer changes, including the demo manifest, cleanly on outer `main` according to repo policy before opening the task. Land component code in its own checkout.

1. In the Genesis TUI, explicitly ask: “Create a new task for a reviewed, read-only Copack inspector using the preinstalled template. Make no KB edits. Give me the task ID and wait for me to select it.”
2. Enter `/resume TASK` with the returned task ID. Ask Genesis to get the selected task's current version and draft the inspector with `space_task-capability-draft`, then use the updated version with `space_task-propose`. Ask for both the task ID and candidate ID. The draft should add or update only `copack-inspect.capability.json`; leave the KB revision unchanged.
3. In the operator terminal at the outer root, substitute the returned IDs for `TASK` and `CANDIDATE`. Review the exact candidate first: expect only the inspector descriptor in the Git diff and an empty KB diff. Proceed only if the review matches that intent.

   ```sh
   bun cospace/src/cli.ts task review genesis TASK
   bun cospace/src/cli.ts task approve genesis TASK CANDIDATE
   bun cospace/src/cli.ts task merge genesis TASK CANDIDATE
   bun cospace/src/cli.ts task activate genesis TASK CANDIDATE
   bun cospace/src/cli.ts capability status genesis
   ```

   Merge lands the reviewed candidate; **activate** is a separate operator action that enables the inspector. This slice supports one preinstalled template. Capability authoring is declarative: the descriptor pins the shipped implementation, and workspace code cannot grant itself access through this workflow. The manager/tool role boundary still relies on the shared manager token and trusted local Git configuration.

4. Reconnect to the Genesis TUI and ask it to call `space_copack-inspect` with no arguments (no paths). Expect the root manifest's package `genesis-demo`, artifact name `readme`, and service declaration `docs-preview` → `readme`. The tool reports names and declarations only; it does not read the artifact, verify publication, or check live service health.
5. To turn the inspector off, run `bun cospace/src/cli.ts capability disable genesis` and confirm with `bun cospace/src/cli.ts capability status genesis`. Disabling does not undo the merge.

## Copack demo: publish the README snapshot

From the outer root with the same `COSPACE_HOME`:

```sh
RELEASE_ID="$(bun cospace/src/cli.ts copack release genesis readme)"
bun cospace/src/cli.ts publish release genesis demo-readme "$RELEASE_ID"
```

`readme` is the artifact ID for the outer `README.md`; `demo-readme` is the publication alias. Release snapshots one existing workspace-relative regular file (up to 32 MiB, on Linux with `/proc`). It accepts no symlinks or directories and runs no builds. The service declaration does not start anything. Publication is independent of inspector activation.

Stop the gateway with Ctrl+C and run `bun cospace/src/cli.ts node start 127.0.0.1 17432` again to load the publication. At `http://127.0.0.1:17432/.well-known/cospace.json`, the signed catalog payload advertises the release ID, the SHA-256 of both the source manifest and the file, and `/spaces/genesis/demo-readme/releases/RELEASE_ID`. For the live check, fetch that exact route and compare the download's SHA-256 with the signed catalog entry. Changing `README.md` does not change the bytes at that route. Repointing or removing the alias can make the old route unavailable after a restart; it cannot make that route serve a different release. Anyone who can reach the gateway can download a published release.
