# Slurm Fair Share Lab — Commands

Cluster: `linux` | Host: `Controller` | Slurm: 20.11.9 | Config: `/slurmdir/slurm-20.11.9/etc/slurm.conf`

---

## 1. Create Linux Users

```bash
sudo adduser user10
sudo adduser user20
```

> On multi-node clusters, `user10` and `user20` must exist with the **same UID/GID on every node**, or their jobs fail on the compute nodes.

---

## 2. Create Accounts (Shares)

```bash
sacctmgr -i add account physics   Fairshare=200
sacctmgr -i add account chemistry Fairshare=100
```

| Account | Fairshare |
|---------|-----------|
| physics | 200 |
| chemistry | 100 |

Shares are **relative among siblings** under `root`.

---

## 3. Add Users to Accounts

```bash
sacctmgr -i add user user10 Account=physics   Fairshare=1
sacctmgr -i add user user20 Account=chemistry Fairshare=1
```

---

## 4. Verify Associations

```bash
sacctmgr show associations
sacctmgr show associations format=cluster,account,user,share
```

> Note: `sacct show associations` is **wrong**. `sacct` shows job accounting; associations come from `sacctmgr`.

Resulting tree (from your output):

```
root
├── root
│   ├── root
│   └── ubuntu
├── chemistry (100)  └── user20 (1)
├── physics   (200)  └── user10 (1)
├── hpcsa     (1)    └── hpc1, hpc2, user1
├── system    (1)    └── user1, user2
└── testaccount (1)
```

Normalized shares among root's children (total 303):

| Account | NormShares |
|---------|-----------|
| physics | 200/303 ≈ 0.66 |
| chemistry | 100/303 ≈ 0.33 |
| hpcsa / system / testaccount | ≈ 0.003 each |

---

## 5. Configure Priority in `slurm.conf`

```bash
cd /slurmdir/slurm-20.11.9/etc/
sudo nano slurm.conf
```

Add (or confirm):

```ini
PriorityType=priority/multifactor
PriorityCalcPeriod=1
PriorityDecayHalfLife=7-0
PriorityWeightFairshare=100000
PriorityWeightAge=1000
```

Without a non-zero `PriorityWeightFairshare`, fair share has no effect on job priority.

---

## 6. Apply Configuration

```bash
sudo service slurmd restart
sudo service slurmctld restart
```

Or, without a restart:

```bash
sudo scontrol reconfigure
```

Verify:

```bash
scontrol show config | grep -E 'PriorityType|PriorityWeightFairshare|PriorityCalcPeriod'
```

---

## 7. Run Test Jobs

```bash
sudo -u user10 sbatch --account=physics   --time=00:02:00 --wrap="timeout 60 sh -c 'while :; do :; done'"
sudo -u user20 sbatch --account=chemistry --time=00:02:00 --wrap="timeout 60 sh -c 'while :; do :; done'"
squeue
```

Or log in as the user:

```bash
su - user10
squeue
```

---

## 8. Inspect Fair Share

```bash
sshare -a -l
sshare -a -l -A physics,chemistry
sshare -u user10 -l
sshare -u user20 -l
```

Custom columns:

```bash
sshare -a --format=User,Account,RawShares,NormShares,RawUsage,EffectvUsage,FairShare
```

> Your original `sshare -u --format=User,fairshare` was wrong: `-u` expects a username, so it consumed `--format=...` as the name. Use `-u user10` or `-a`.

Priority breakdown of pending jobs:

```bash
sprio -l
sprio -w
```

---

## 9. Expected Results

| Stage | Expected |
|-------|----------|
| Before jobs | `RawUsage` = 0; `NormShares` ≈ 0.66 (physics), ≈ 0.33 (chemistry) |
| After jobs (+1 `PriorityCalcPeriod`) | `RawUsage` non-zero for user10 and user20 |
| Ranking | With similar usage, `physics` keeps the higher `FairShare` (twice the share) |

`RawUsage` updates only once per `PriorityCalcPeriod`, so wait one cycle after jobs finish.

---

## 10. Command Cheat Sheet

| Task | Command |
|------|---------|
| Add Linux user | `sudo adduser <user>` |
| Add account | `sacctmgr -i add account <acct> Fairshare=<n>` |
| Add user to account | `sacctmgr -i add user <user> Account=<acct> Fairshare=<n>` |
| Change shares | `sacctmgr -i modify account <acct> set fairshare=<n>` |
| Show associations | `sacctmgr show associations` |
| Show fair share | `sshare -a -l` |
| Show job priority | `sprio -l` |
| Reload config | `sudo scontrol reconfigure` |
| Restart daemons | `sudo service slurmctld restart && sudo service slurmd restart` |

---

## 11. Troubleshooting

| Symptom | Cause / Fix |
|---------|-------------|
| `FAIRSHARE` = 0 in `sprio` | `PriorityWeightFairshare` unset or 0 |
| `sshare` empty | `slurmdbd` not running; check `sacctmgr show cluster` |
| `RawUsage` stays 0 | Wait one `PriorityCalcPeriod`; confirm jobs actually ran |
| Jobs fail on compute nodes | User missing or UID mismatch on those nodes |
| Config changes not visible | Copy `slurm.conf` to all nodes, then `scontrol reconfigure` |
