# Project memory

## Product intent & audience

- `vm_health_check.sh` at project root: evaluates VM health via CPU, memory, and root disk usage; each resource HEALTHY if usage < 60%, else NOT HEALTHY; prints per-resource lines plus OVERALL STATUS; exit code reflects overall health for cron/automation.
- Target VMs are always Ubuntu.
- Supports `explain` argument: prints plain-language reasons per resource (e.g., MB memory available, cores sampled, GB disk free/total) and an overall explanation (all below 60% vs. which resource crossed threshold).
- Unknown arguments show a friendly usage message; `--help` shows usage.

## Brand personality & voice

- Practical, concise technical assistant tone; plain-English explanations with run instructions after delivery.

## Visual design & UX direction

- CLI tooling: simple, readable terminal output; per-resource status lines, optional explanation lines beneath each.

## Decisions, constraints & rationale

- Portable, dependency-free shell: integer comparisons instead of `bc` (not installed); avoid leftover helper code.
- CPU sampled over 1s; disk check targets root filesystem.
- Exit codes reflect overall health for automated jobs.

## Open questions & assumptions

- Assumes Ubuntu with standard tools (`top`/`/proc`, `df`, `free`).
- Threshold fixed at 60%; user may want per-resource thresholds, other mount points, or extra checks (load average, etc.).