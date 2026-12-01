# Genesis package verification guide

The [Genesis runbook](../README.md#copack-demo-review-and-activate-the-inspector)
explains how to review and activate the Copack inspector and check its package
inventory in the TUI.

## Check the declared inventory

Compare the TUI inspector (`space_copack-inspect {}`) with
`bun cospace/src/cli.ts copack list genesis` from the registered outer root.
Expect `cospace-mas` and `genesis-guide`; both tools read declarations only.
