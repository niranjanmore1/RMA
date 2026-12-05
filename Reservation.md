# Slurm Reservations — Lab Documentation

**Reference (official):**
- Slurm Advanced Resource Reservation Guide: https://slurm.schedmd.com/reservations.html
- `scontrol` man page: https://slurm.schedmd.com/scontrol.html

---

## 1. Overview

A **reservation** sets aside specific resources (nodes, cores, licenses) for a defined time window, for specific users or accounts. Only the users/accounts named in the reservation can run jobs on the reserved resources during that window.

Typical uses:
- Dedicated time for a user/group (demos, exams, deadlines)
- Maintenance windows
- Guaranteeing resources for a specific project

---

## 2. Prerequisites — `slurm.conf`

Resource selection plugin used in this lab:

```ini
SelectType=select/cons_tres
SelectTypeParameters=CR_Core_Memory
```

| Parameter | Meaning |
|---|---|
| `SelectType=select/cons_tres` | Consumable-resources plugin with generic TRES support (cores, memory, GPUs) |
| `SelectTypeParameters=CR_Core_Memory` | Cores and memory are the consumable resources |

Verify the active configuration:

```bash
scontrol show config | grep -E "SelectType|SelectTypeParameters"
```

Expected:

```
SelectType              = select/cons_tres
SelectTypeParameters    = CR_CORE_MEMORY
```

> After editing `slurm.conf`, run `sudo scontrol reconfigure` (or restart `slurmctld`/`slurmd`). Changing `SelectType` generally requires a daemon restart.

---

## 3. Create a Reservation

You must be `root` or the `SlurmUser` (or have operator/admin privileges) to create reservations.

```bash
sudo scontrol create reservation ReservationName=mres StartTime=now Duration=120 Nodes=Controller Users=user10
```

Expected output:

```
Reservation created: mres
```

### Parameter breakdown

| Parameter | Value | Meaning |
|---|---|---|
| `ReservationName` | `mres` | Name of the reservation (used by jobs to target it) |
| `StartTime` | `now` | Reservation begins immediately |
| `Duration` | `120` | Length in **minutes** (120 min = 2 hours) |
| `Nodes` | `Controller` | Node(s) to reserve |
| `Users` | `user10` | Only this user may use the reservation |

### Other useful parameters

| Parameter | Description |
|---|---|
| `EndTime=` | Alternative to `Duration` (e.g. `EndTime=2026-12-05T18:00:00`) |
| `Accounts=` | Allow specific Slurm accounts (e.g. `Accounts=physics`) |
| `NodeCnt=` | Reserve N nodes chosen by Slurm instead of naming them |
| `CoreCnt=` | Reserve a number of cores rather than whole nodes |
| `PartitionName=` | Reserve nodes from a given partition |
| `Flags=` | Behavior flags: `MAINT`, `IGNORE_JOBS`, `DAILY`, `WEEKLY`, `FLEX`, etc. |
| `Licenses=` | Reserve licenses |

Time formats accepted: `now`, `now+1hour`, `HH:MM[:SS]`, `YYYY-MM-DD[THH:MM[:SS]]`.
Duration formats accepted: minutes, `HH:MM:SS`, `days-hours:minutes:seconds`, or `UNLIMITED`.

---

## 4. View Reservations

```bash
scontrol show reservation
scontrol show reservation mres
```

Example output (values will differ on your system):

```
ReservationName=mres StartTime=2026-12-05T10:00:00 EndTime=2026-12-05T12:00:00 Duration=02:00:00
   Nodes=Controller NodeCnt=1 CoreCnt=<n> Features=(null) PartitionName=(null) Flags=SPEC_NODES
   TRES=cpu=<n>
   Users=user10 Groups=(null) Accounts=(null) Licenses=(null) State=ACTIVE BurstBuffer=(null)
   MaxStartDelay=(null)
```

Also:

```bash
sinfo -T          # list reservations
sinfo -T -N       # (node-oriented view of reservations where supported)
```

---

## 5. Run Jobs in the Reservation

The permitted user (`user10`) must specify the reservation when submitting.

Interactive:

```bash
su - user10
srun --reservation=mres -N1 hostname
```

Batch script:

```bash
cat > ~/res_test.sh << 'EOF'
#!/bin/bash
#SBATCH --job-name=res_test
#SBATCH --reservation=mres
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --time=00:10:00
#SBATCH --output=res_test_%j.out

hostname
date
EOF

sbatch ~/res_test.sh
```

Check that the job is using the reservation:

```bash
squeue -u user10
scontrol show job <JOBID> | grep -i reservation
```

Expected:

```
Reservation=mres
```

**Negative test** — a different user submitting to the reservation is rejected:

```bash
su - user20
sbatch --reservation=mres ~/res_test.sh
```

Expected error:

```
sbatch: error: Batch job submission failed: Access denied to requested reservation
```

---

## 6. Update a Reservation

```bash
# Extend duration by 60 minutes
sudo scontrol update ReservationName=mres Duration=+60

# Add another user
sudo scontrol update ReservationName=mres Users=+user20

# Remove a user
sudo scontrol update ReservationName=mres Users=-user20

# Replace the user list
sudo scontrol update ReservationName=mres Users=user10,user20
```

---

## 7. Delete a Reservation

```bash
sudo scontrol delete ReservationName=mres
```

Verify:

```bash
scontrol show reservation
```

Expected:

```
No reservations in the system
```

> Reservations also expire automatically at `EndTime`.

---

## 8. Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `Invalid user id` | User does not exist on the controller | Check with `id user10` |
| `Access denied to requested reservation` | Job submitted by a user/account not in the reservation | Add user with `Users=+<user>` |
| `Reservation has not been created: Invalid node name` | Wrong hostname in `Nodes=` | Check names with `sinfo -N -l` |
| Job stays `PENDING (ReqNodeNotAvail, Reserved for maintenance)` | Reservation (often with `MAINT` flag) overlaps requested time | Reduce job `--time` or wait/delete reservation |
| `Duration` seems wrong | `Duration` is in minutes, not seconds | `Duration=120` = 2 hours |
| Reservation not honored after config edit | `slurmctld` not reconfigured | `sudo scontrol reconfigure` |

Useful logs:

```bash
sudo tail -f /var/log/slurm/slurmctld.log
```

(Path depends on `SlurmctldLogFile` in `slurm.conf`.)

---

## 9. Quick Command Reference

```bash
# Create
sudo scontrol create reservation ReservationName=mres StartTime=now Duration=120 Nodes=Controller Users=user10

# Show
scontrol show reservation mres

# Use
srun --reservation=mres -N1 hostname
sbatch --reservation=mres job.sh

# Update
sudo scontrol update ReservationName=mres Duration=+60

# Delete
sudo scontrol delete ReservationName=mres
```
