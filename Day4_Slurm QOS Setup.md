# Slurm QOS Commands

Accounts, QOS, users and QOS assignment using `sacctmgr`, plus the required `slurm.conf` changes.

> Requires `slurmdbd` running with accounting storage configured. Run `sacctmgr` as root/SlurmUser (`sudo`).

---

## 1. Create Accounts

```bash
sudo sacctmgr -i add account hpcsa  Description="hpc students"  Organization="C-DAC"
sudo sacctmgr -i add account system Description="hpc employee"  Organization="C-DAC"
```

## 2. Create QOS

```bash
sudo sacctmgr -i add qos critical Priority=100
sudo sacctmgr -i add qos low      Priority=10
```

## 3. Create Linux Users and Add Them to Accounts

```bash
sudo adduser hpc1
sudo adduser hpc2
sudo adduser user1
sudo adduser user2

sudo sacctmgr -i add user hpc1  account=hpcsa
sudo sacctmgr -i add user hpc2  account=hpcsa
sudo sacctmgr -i add user user1 account=system
sudo sacctmgr -i add user user2 account=system

# user1 is also a member of hpcsa (needed before QOS can be set on that association)
sudo sacctmgr -i add user user1 account=hpcsa
```

## 4. Assign QOS to Users

```bash
sudo sacctmgr -i modify user hpc1  account=hpcsa  set qos+=low
sudo sacctmgr -i modify user hpc2  account=hpcsa  set qos+=low
sudo sacctmgr -i modify user user1 account=hpcsa  set qos+=critical
sudo sacctmgr -i modify user user1 account=system set qos+=critical
sudo sacctmgr -i modify user user2 account=system set qos+=critical
```

## 5. Changes in `slurm.conf`

```conf
PriorityType=priority/multifactor
AccountingStorageEnforce=associations,limits,qos
PriorityWeightQOS=1000
PartitionName=debug Nodes=ALL Default=YES QOS=low AllowQos=low,critical MaxTime=INFINITE State=UP
```

Apply the changes:

```bash
sudo systemctl restart slurmctld
sudo scontrol reconfigure
```

---

## 6. Verify

```bash
sacctmgr show account format=Account,Descr,Org
sacctmgr show qos format=Name,Priority
sacctmgr show assoc format=Cluster,Account,User,QOS
scontrol show partition debug
```

Test submission:

```bash
sudo -u hpc1  sbatch --qos=low      --wrap="sleep 60"
sudo -u user1 sbatch --qos=critical --wrap="sleep 60"
squeue -o "%.8i %.9u %.10a %.8q %.10Q %.8T"
```

Expected: `hpc1` job shows QOS `low` (priority factor lower); `user1` job shows QOS `critical`. `hpc1` using `--qos=critical` is rejected.

---

## Fixes Applied to Original Commands

| Issue | Fix |
|---|---|
| `Origanization=` typo in the `hpcsa` account | Changed to `Organization=` |
| `C-CDAC` vs `C-DAC` inconsistent | Both use `C-DAC` |
| `add`/`modify` without `-i` prompt for confirmation | Added `-i` everywhere |
| `modify user user1 account=hpcsa` fails: user1 was never added to `hpcsa` | Added `sacctmgr -i add user user1 account=hpcsa` |
| `AllowQos=low` on the partition blocks `critical` jobs from `debug` | Changed to `AllowQos=low,critical` |
