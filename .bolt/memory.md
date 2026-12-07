# Project memory

## Product intent & audience

- `vm_health_check.sh` at project root: evaluates VM health via CPU, memory, and root disk usage; each resource HEALTHY if usage < 60%, else NOT HEALTHY; prints per-resource lines plus OVERALL STATUS; exit code reflects overall health for cron/automation.
- Target VMs are always Ubuntu; deployed on an AWS EC2 Ubuntu instance by the user.
- Supports `explain` argument: prints plain-language reasons per resource (e.g., MB memory available, cores sampled, GB disk free/total) and an overall explanation (all below 60% vs. which resource crossed threshold).
- Unknown arguments show a friendly usage message; `--help` shows usage.
- `README.md` added documenting setup on AWS EC2 (instance creation, script creation, permissions, execution), both usage modes with sample output, exit codes, sample cron line, requirements, and a note that the repo is private (GitHub auth required to clone/view).

## Brand personality & voice

- Practical, concise technical assistant tone; plain-English explanations with run instructions after delivery.

## Visual design & UX direction

- CLI tooling: simple, readable terminal output; per-resource status lines, optional explanation lines beneath each.
- README follows the same plain, structured style: what it does → setup steps → usage with sample output → extras for automation.

## Decisions, constraints & rationale

- Portable, dependency-free shell: integer comparisons instead of `bc` (not installed); avoid leftover helper code.
- CPU sampled over 1s; disk check targets root filesystem.
- Exit codes reflect overall health for automated jobs.
- Documented `chmod 777 vm_health_check.sh` as the user's actual permission step in README (even though 755/`+x` would be more conventional).

## Open questions & assumptions

- Assumes Ubuntu with standard tools (`top`/`/proc`, `df`, `free`).
- Threshold fixed at 60%; user may want per-resource thresholds, other mount points, or extra checks (load average, etc.).
- Repo is private; GitHub authentication required for access — syncing via Bolt's GitHub integration.