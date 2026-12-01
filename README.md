# Genesis — the CoSpace development space

This outer repository owns the Genesis team and runbook. The `cospace/`, `cospace-mas/`, and `cospace-kb/` directories are separate component checkouts used by the same space. Changes in a component checkout belong in that checkout's Git history; a Genesis task branch versions what this outer repository tracks.

`Research/` is a separate Git checkout in this workspace. `Research/KOS/` explores a knowledge system that could eventually replace the TerminusDB-backed implementation in `cospace-kb`. KOS keeps its own project knowledge in `knowledge/atoms/`; Genesis continues to use `cospace-kb`.

## Live verification

On 2026-12-01, Genesis completed these checks with the configured live provider:

| Check | Result |
| --- | --- |
| KB-grounded TUI chat | Two replies in one session, both citing `home`. |
| Reviewed Copack inspector | The manager drafted the descriptor in a resumed task. The operator reviewed the descriptor-only Git diff and empty KB diff, merged `7eaafdd`, and activated the inspector separately. The TUI inventory matched `copack list genesis`. |
| Paired Git and KB merge | The manager drafted the [guide update](genesis-guide/README.md#check-the-declared-inventory), wrote `genesis-copack-verification` on the task KB branch, and proposed the pair. The operator committed the Markdown in the task worktree because Genesis has no Git-writing specialist. After an advisory review and operator approval, Git landed at `2df58c9`, both merge receipts matched the candidate, and a fresh manager session retrieved the page from KB main. |

The [README snapshot publication check](#copack-demo-publish-the-readme-snapshot) is still pending.

The task-scoped patch pilot in the [CoSpace runbook](cospace/README.md#task-scoped-patch-pilot) is verified only by the repeatable Docker `smoke:task` check against scripted ACP and real MAS/MCP, Git, and TerminusDB. It has not yet been exercised with the live Genesis provider. Genesis remains human-gated: this work did not change the live authority policy, approve any candidate, or restart or reconfigure the live composed runtime.

The live runbook proposal remains at task `68a60787-6601-4bd3-844f-1450e62bb32e`, candidate `851bb833edc6a963d22fef85e387f0976889a7549f7de8b35ee11299ba33648b`, in `proposed` status awaiting operator approval under the current policy. The committed `docs-builder` and `candidate-reviewer` definitions remain on the `genesis/docs-builder` branch; outer `main` does not have them.

## Verify a live conversation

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

Ask a follow-up that depends on the reply, such as “Which part of that came from the home page?” Expect two visible assistant replies in one TUI session, grounded in the Genesis KB.

If the TUI connects but delivers no text, record the displayed status/error and check `bun cospace/src/cli.ts space logs genesis`. **Ready** confirms that the manager session opened; it does not prove that the configured model can answer. If `/ask` and WebSocket both fail, check the Genesis runtime's provider login and model entitlement; if `/ask` works but the TUI does not, focus on streaming, input, and rendering. `/auth` in the TUI is for the standalone MAS Compose service: use `space auth genesis` for this gateway.

## Reload Genesis after code updates

From this outer root, use the same `COSPACE_HOME` as above. Before upgrading an existing deployment, back up the private node state (including activation records and release snapshots), the outer Git repository (including `refs/cospace/`), and the matching TerminusDB volume. For scoped database credentials, existing layouts, and upgrade precautions, see the [CoSpace KB runbook](cospace-kb/README.md#terminusdb-provisioning-and-existing-volumes).

Stop the gateway first: use Ctrl+C for a foreground process, or stop the user service if you started it under one (`systemctl --user stop cospace-genesis` for the transient unit used in the live run). For a consistent volume backup, bring the stack down before archiving the TerminusDB volume, then restart with the same registration:

```sh
bun cospace/src/cli.ts node down
```

`node down` preserves volumes. After the backup, start the gateway with `bun cospace/src/cli.ts node start 127.0.0.1 17432` (or your service launcher). Once it is ready, run `bun cospace/src/cli.ts capability status genesis` and reconnect using the TUI command above. If task status works but capability status returns HTTP 404 after a code update, check whether the task controller was restarted with the updated launcher configuration.

## Give someone read-only Genesis KB access

Issue a separate bearer credential instead of sharing the manager token:

```sh
bun cospace/src/cli.ts space collaborator add genesis alice
bun cospace/src/cli.ts space collaborator list genesis
```

The first command prints the credential once. Restart the node before using it. It grants only `GET /spaces/genesis/knowledge/pages/:slug` and `GET /spaces/genesis/knowledge/search?q=...`, including `pages/home`. It is not a TUI login. To remove the grant, run `bun cospace/src/cli.ts space collaborator revoke genesis alice` and restart the node; the old gateway honors its startup configuration until it stops. The gateway and its loopback KB backend assume a trusted local host.

## Copack: packages inside a space

Copack describes what packages contribute to a space before anything is built or published. A space can have zero, one, or many packages. Genesis lists two member directories in [`.space/space.yaml`](.space/space.yaml), each with its own `copack.json`:

- `cospace-mas/` is a separate checkout and a JavaScript-backed member. Its Copack manifest extends the adjacent `package.json`, which owns the package name, version, dependencies, and scripts. Copack declares the `manager-runtime` and `manager-tui` artifacts and the `manager-chat` service associated with `manager-runtime`.
- [`genesis-guide/`](genesis-guide/) is a custom member with no native manifest. It declares its name and the `verification-guide` artifact.

From the outer root, `bun cospace/src/cli.ts copack list genesis` prints the declared members and their contributions from the registered workspace. See the [package membership schema](cospace/README.md#copack-package-membership) for the manifest fields and path rules. The outer [`copack.json`](copack.json) remains the separate root-only README release demo below.

## Copack demo: review and activate the inspector

Use the existing task-enabled Genesis registration and [reload after code updates](#reload-genesis-after-code-updates) first. If `capability status genesis` already reports an active inspector, skip to step 4 to verify it. An implementation change requires a freshly reviewed descriptor and activation. Task review and merge require a clean tracked outer `main` and index. Check `copack list genesis` before opening the task to confirm the component manifest is present in the nested checkout.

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

4. Reconnect to the Genesis TUI and ask: “Call `space_copack-inspect` with `{}`. List the two package names, say where each name comes from, and explain what each contributes.” Expect `cospace-mas` (identity from `package.json`, no version currently declared), with `manager-runtime`, `manager-tui`, and `manager-chat` → `manager-runtime`; and `genesis-guide` (identity from `copack.json`), with `verification-guide`. Compare with `copack list genesis`. The tool describes declarations; it does not open artifact files or verify publication or service health. This check can be completed without publishing either member or running the separate release demo.
5. To turn the inspector off, run `bun cospace/src/cli.ts capability disable genesis` and confirm with `bun cospace/src/cli.ts capability status genesis`. Disabling does not undo the merge.

## Copack demo: publish the README snapshot

From the outer root with the same `COSPACE_HOME`:

```sh
RELEASE_ID="$(bun cospace/src/cli.ts copack release genesis readme)"
bun cospace/src/cli.ts publish release genesis demo-readme "$RELEASE_ID"
```

`readme` is the artifact ID for the outer `README.md`; `demo-readme` is the publication alias. Release snapshots one existing workspace-relative regular file (up to 32 MiB, on Linux with `/proc`). It accepts no symlinks or directories and runs no builds. The service declaration does not start anything. Publication is independent of inspector activation.

Stop the gateway with Ctrl+C and run `bun cospace/src/cli.ts node start 127.0.0.1 17432` again to load the publication. At `http://127.0.0.1:17432/.well-known/cospace.json`, the signed catalog payload advertises the release ID, the SHA-256 of both the source manifest and the file, and `/spaces/genesis/demo-readme/releases/RELEASE_ID`. For the live check, fetch that exact route and compare the download's SHA-256 with the signed catalog entry. Changing `README.md` does not change the bytes at that route. Repointing or removing the alias can make the old route unavailable after a restart; it cannot make that route serve a different release. Anyone who can reach the gateway can download a published release.
