# Fair Share in Slurm — Documentation

> Summary of the official SchedMD documentation, rewritten in my own words with ready-to-run commands.
> Official sources:
> - Fair Tree: https://slurm.schedmd.com/fair_tree.html
> - Multifactor Priority: https://slurm.schedmd.com/priority_multifactor.html
> - Classic Fairshare: https://slurm.schedmd.com/classic_fair_share.html
> - `sshare`: https://slurm.schedmd.com/sshare.html
> - `slurm.conf`: https://slurm.schedmd.com/slurm.conf.html

---

## 1. What is Fair Share?

Fair share is one of the factors in Slurm's **multifactor priority plugin** (`priority/multifactor`). It compares the portion of the cluster that was **promised** to an account/user (their *shares*) against how much they have actually **consumed** (their *usage*).

- Under-using your share → higher priority for your new jobs.
- Over-using your share → lower priority.
- Past usage decays over time (half-life), so recent usage matters most.

Fair share needs the **Slurm Accounting Database** (`slurmdbd`) to supply shares and usage.

---

## 2. Where Fair Share Fits in Job Priority

The multifactor plugin computes a weighted sum of factors:

```
Job_priority =
    site_factor
  + PriorityWeightAge       * age_factor
  + PriorityWeightAssoc     * assoc_factor
  + PriorityWeightFairshare * fairshare_factor
  + PriorityWeightJobSize   * job_size_factor
  + PriorityWeightPartition * partition_factor
  + PriorityWeightQOS       * qos_factor
  + TRES factors ...
```

- Every factor is a number between 0.0 and 1.0.
- **Default weight of every factor is 0** — fair share has no effect until you set `PriorityWeightFairshare`.
- Use weights large enough (docs suggest ~1000+ for dominant factors) so floating-point differences aren't lost to rounding.
- Example split from the docs: fair share dominant (~70%), job size and age ~15% each, partition and QOS 0.

---

## 3. Fair Share Algorithms

| Algorithm | Status |
|-----------|--------|
| **Fair Tree** | Default since Slurm 19.05 |
| **Classic** | Only if `PriorityFlags=NO_FAIR_TREE` is set |

### 3.1 Fair Tree (default)

Contributed by Brigham Young University (Ryan Cox, Levi Morrison).

**Core idea:** every user under one account is ranked ahead of (or behind) every user under a sibling account — at every level of the account tree. One heavy user cannot drag down the standing of an entire well-behaved account's siblings, and accounts' shares are respected hierarchically.

**Level Fairshare (Level FS)** is computed per association (account or user) among its siblings:

```
Level FS = Norm Shares / Effective Usage
```

- Level FS > 1 → under-served (used less than its share)
- Level FS < 1 → over-served
- Associations with no usage get an effectively infinite Level FS.

**Ranking procedure (single tree traversal):**

1. Start at the root account; rank its children by Level FS (highest first).
2. Visit the highest-ranked child; if it is an account, recurse into its children the same way.
3. Users are ranked in pre-order as they're found.
4. The user's final FairShare factor is derived from their rank (rank 1 = highest priority, factor near 1.0).

**Ties:** sibling users with identical Level FS get the same rank.

Notes:
- All users are ranked, active or not.
- `Norm Usage` is still displayed by `sshare` but is not used by Fair Tree.
- `scontrol reconfigure` does not trigger an immediate recalculation; wait for the next `PriorityCalcPeriod`.

### 3.2 Classic Fairshare (legacy)

Enable only with `PriorityFlags=NO_FAIR_TREE`.

Simplified formula:

```
F = 2 ^ ( -U / S / d )
```

| Symbol | Meaning |
|--------|---------|
| F | fair-share factor (0 to 1) |
| S | normalized shares |
| U | normalized usage, with half-life decay applied |
| d | `FairShareDampeningFactor` (default 1) |

Interpretation:
- **F = 0.5** → used exactly the allocated share
- **F > 0.5** → used less than allocated
- **F < 0.5** → used more than allocated

Usage decay: usage drops to half its value after `PriorityDecayHalfLife` seconds with no new usage.

---

## 4. Configuration

### 4.1 `slurm.conf`

```ini
# --- Accounting (required for fair share) ---
AccountingStorageType=accounting_storage/slurmdbd
AccountingStorageEnforce=associations

# --- Priority ---
PriorityType=priority/multifactor
PriorityCalcPeriod=5                 # minutes between usage recalculation
PriorityDecayHalfLife=7-0            # usage half-life (days-hours)
PriorityUsageResetPeriod=NONE        # NONE, DAILY, WEEKLY, MONTHLY, QUARTERLY, YEARLY

PriorityWeightFairshare=100000
PriorityWeightAge=1000
PriorityWeightJobSize=1000
PriorityWeightPartition=1000
PriorityWeightQOS=0

# Fair Tree is the default. To force classic instead:
# PriorityFlags=NO_FAIR_TREE
```

Apply:

```bash
sudo scontrol reconfigure
```

### 4.2 Key parameters

| Parameter | Purpose |
|-----------|---------|
| `PriorityType` | Must be `priority/multifactor` |
| `PriorityWeightFairshare` | Weight of the fair-share factor (default 0 = disabled) |
| `PriorityDecayHalfLife` | How fast old usage fades |
| `PriorityCalcPeriod` | How often usage/fair-share is recalculated |
| `PriorityUsageResetPeriod` | Periodically wipe all usage (e.g. per-semester) |
| `PriorityFlags` | `NO_FAIR_TREE` selects classic; other flags tune normalization |
| `FairShareDampeningFactor` | Classic algorithm only; sharpens/softens usage penalty |

---

## 5. Assigning Shares (`sacctmgr`)

Shares are set on associations in the accounting database.

```bash
# Create accounts and users
sudo sacctmgr add account research Description="Research dept" Organization=cdac
sudo sacctmgr add account students parent=research Description="Students" Organization=cdac
sudo sacctmgr add user alice Account=students
sudo sacctmgr add user bob   Account=students

# Set shares (relative weights among siblings)
sudo sacctmgr modify account research set fairshare=60
sudo sacctmgr modify account students set fairshare=40
sudo sacctmgr modify user alice set fairshare=30
sudo sacctmgr modify user bob   set fairshare=10

# Verify
sacctmgr show assoc format=cluster,account,user,fairshare
```

Shares are **relative** among siblings — 60/40 means 60% vs 40% of the parent's allocation, not absolute numbers.

---

## 6. Inspecting Fair Share

### `sshare`

```bash
sshare                      # your own associations
sshare -a                   # all users
sshare -al                  # long format (includes Level FS)
sshare -u alice             # one user
sshare -A students -l       # one account, long
```

Key columns:

| Column | Meaning |
|--------|---------|
| `RawShares` | Shares assigned via `sacctmgr` |
| `NormShares` | Share as a fraction of the siblings' total |
| `RawUsage` | Decayed accumulated usage (TRES-seconds) |
| `NormUsage` | Usage as a fraction of total (not used by Fair Tree) |
| `EffectvUsage` | Usage including children's, relative to parent |
| `FairShare` | Final factor used in priority (0–1) |
| `Level FS` | Per-level ratio used by Fair Tree (`-l` flag) |

### `sprio`

```bash
sprio -l                    # priority breakdown of pending jobs
sprio -j <jobid>            # one job
sprio -w                    # show configured weights
```

Look at the `FAIRSHARE` column to see its contribution to each job.

---

## 7. Quick Test Procedure

```bash
# 1. Confirm plugin and weights
scontrol show config | grep -i priority

# 2. Confirm accounting is running
sacctmgr show cluster

# 3. Submit jobs as different users
sudo -u alice sbatch --wrap="sleep 300"
sudo -u bob   sbatch --wrap="sleep 300"

# 4. Watch priorities and standing
sprio -l
sshare -al
```

Expected: the user who has used less of their allocated share shows a higher `FAIRSHARE` value in `sprio`.

---

## 8. Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| `FAIRSHARE` always 0 in `sprio` | `PriorityWeightFairshare` unset (default 0) |
| `sshare` shows nothing | `slurmdbd` not running or associations missing |
| Changes not visible after reconfigure | Wait one `PriorityCalcPeriod` |
| All users have same priority | Weight too small, or no usage recorded yet |
| Usage never decays | `PriorityDecayHalfLife=0` (decay disabled) |

---

## 9. Summary

- Fair share = promised share vs. consumed usage, with half-life decay.
- Needs `slurmdbd` + `priority/multifactor` + non-zero `PriorityWeightFairshare`.
- **Fair Tree** (default since 19.05) ranks users hierarchically by Level FS; **Classic** uses `F = 2^(-U/S/d)`.
- Set shares with `sacctmgr`; inspect with `sshare -al` and `sprio -l`.
