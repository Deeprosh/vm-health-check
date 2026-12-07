# VM Health Check Script

A shell script that analyzes the health of an Ubuntu virtual machine based on **CPU**, **memory**, and **disk space** usage. A resource is marked **HEALTHY** when its usage is below 60%, and **NOT HEALTHY** when it is 60% or higher. The script also prints an overall VM status and can explain the reason behind each result.

---

## Overview

The script:

- Measures **CPU usage** by sampling `/proc/stat` over a 1-second interval.
- Measures **memory usage** from `/proc/meminfo` (used memory vs. total memory).
- Measures **disk usage** of the root filesystem (`/`) using `df`.
- Compares each value against the **60% threshold**:
  - Usage **below 60%** → `HEALTHY`
  - Usage **at or above 60%** → `NOT HEALTHY`
- Prints an **OVERALL STATUS** line for the VM.
- Exits with code `0` when healthy and `1` when not healthy, so it can be used in cron jobs or automation.
- Uses only standard tools available on Ubuntu (`awk`, `df`, `sleep`, `nproc`) — no extra packages required.

---

## How I Set It Up

1. **Created an EC2 instance on AWS** running Ubuntu.
2. Connected to the instance (SSH) and created the script file:
   ```bash
   vi vm_health_check.sh
   ```
   (added the script contents and saved the file)
3. **Set permissions** on the script to make it executable:
   ```bash
   chmod 777 vm_health_check.sh
   ```
4. **Executed the script** to check the VM's health:
   ```bash
   ./vm_health_check.sh
   ```

---

## Usage

### 1. Basic health check

```bash
./vm_health_check.sh
```

Sample output:

```
======================================
        VM HEALTH CHECK REPORT
======================================
Threshold: usage below 60% = healthy
--------------------------------------
CPU          :    22%  [HEALTHY]
Memory       :    17%  [HEALTHY]
Disk (/)     :     1%  [HEALTHY]
--------------------------------------
OVERALL STATUS : HEALTHY
======================================
```

### 2. Health check with explanation

```bash
./vm_health_check.sh explain
```

When the `explain` argument is passed, the script prints the same report **plus the reason for each resource's status**, showing the statistics behind the result — for example:

```
CPU          :    24%  [HEALTHY]
             reason: CPU is 24% used over a 1-second sample across 4 core(s).
             A healthy VM keeps sustained CPU use below 60%; higher means
             processes are competing for processor time.
Memory       :    16%  [HEALTHY]
             reason: Memory is 16% used (321920 MB of 386466 MB still
             available). Below 60% use, the VM has room to work without
             swapping; above it, the system is close to memory pressure.
Disk (/)     :     1%  [HEALTHY]
             reason: The root filesystem is 1% used (8.0 GB free of 8.0 GB).
             Below 60% there is plenty of space for logs and updates; above
             it, the VM risks running out of disk.
```

The overall status line is also explained: it states that the VM is healthy because all resources are used below 60%, or points out which resource(s) crossed the threshold.

### 3. Help / invalid arguments

```bash
./vm_health_check.sh --help     # shows usage
./vm_health_check.sh bogus      # friendly usage message, exit code 2
```

---

## Exit Codes

| Code | Meaning                          |
|------|----------------------------------|
| 0    | All resources healthy            |
| 1    | At least one resource NOT HEALTHY|
| 2    | Unknown argument passed          |

This makes the script suitable for automated monitoring, e.g. a cron job:

```bash
*/15 * * * * /home/ubuntu/vm_health_check.sh >> /var/log/vm_health.log 2>&1
```

---

## Requirements

- Ubuntu (target VMs are always Ubuntu)
- Standard tools: `bash`, `awk`, `df`, `sleep`, `nproc` (all preinstalled)

---

## Repository Notes

This project was built in Bolt and stored in a GitHub repository. The repository is **private**, so GitHub authentication (signing in / authorizing access) is required to view or clone it:

```bash
git clone git@github.com:<your-username>/<repo-name>.git
```
