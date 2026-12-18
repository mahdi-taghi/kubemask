# Try KubeMask as an offline kubectl plugin

Run this from the repository root in Bash with `kubectl` and a trusted
[`kubemask` installation](../SECURITY.md#verify-a-release) on your PATH.
The [kubectl plugin convention](https://kubernetes.io/docs/tasks/extend-kubectl/kubectl-plugins/)
lets you call a local executable named `kubectl-kubemask` as `kubectl kubemask`.

The example checks for a conflicting plugin before changing PATH, including
a more specific plugin that could handle `inspect`. It copies the binary to
a temporary directory and compares three inspections of the same
[fictional List](../examples/list.yaml).

```bash
(
  set -eu
  for name in kubectl-kubemask kubectl-kubemask-inspect; do
    if command -v "$name" >/dev/null; then
      echo "Already installed: $name. Check kubectl plugin list first." >&2
      exit 1
    fi
  done

  binary=$(type -P kubemask)
  work=$(mktemp -d)
  trap 'rm -r "$work"' EXIT
  cp "$binary" "$work/kubectl-kubemask"
  chmod u+x "$work/kubectl-kubemask"
  export PATH="$work:$PATH"
  export KUBECONFIG="$work/empty-config"
  : > "$KUBECONFIG"

  kubemask inspect examples/list.yaml -o json > "$work/direct.json"
  kubectl kubemask inspect examples/list.yaml -o json > "$work/plugin.json"
  kubectl kubemask inspect - -o json < examples/list.yaml > "$work/stdin.json"
  cmp "$work/direct.json" "$work/plugin.json"
  cmp "$work/direct.json" "$work/stdin.json"
  cat "$work/plugin.json"
)
```

With kubectl v1.38.0 and KubeMask v0.6.1 on macOS, all three commands
exited with status 0 and produced identical JSON. The comparisons are
silent on success. The report says `zero_matches` because the example
Service selects no Pods. The inspection itself completed successfully.

The subshell stops on an error, deletes the temporary plugin and reports
on exit, and leaves the parent shell's PATH and kubeconfig unchanged.
No shell profile is edited. These commands read only the supplied objects.
`inspect --live` is a separate mode that contacts a cluster. Do not use
that flag for this offline check.
