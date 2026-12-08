# OpenPBS: Architecture, Commands and Queue Management

## 1. Overview

OpenPBS is a workload manager and job scheduler for HPC clusters. Users submit batch or interactive jobs, and OpenPBS decides where and when they run on the available compute nodes.

---

## 2. Core Components

| Component | Daemon | Role |
|-----------|--------|------|
| Server | `pbs_server` | Receives job submissions, maintains job and queue states, enforces policies, tracks node availability |
| Scheduler | `pbs_sched` | Analyzes queued jobs and decides which jobs run on which nodes |
| MoM (Machine Oriented Mini-server) | `pbs_mom` | Execution agent on every compute node. Launches the job, monitors resource consumption, and cleans up after completion |

---

## 3. Execution Flow

1. **User submits a script** using `qsub`.
2. **`pbs_server`** validates the request and places the job in a queue.
3. **`pbs_sched`** evaluates cluster availability and assigns compute nodes.
4. **`pbs_server`** dispatches the job to the compute node's `pbs_mom`.
5. **`pbs_mom`** runs the script and returns the output.

```
User --qsub--> pbs_server --> pbs_sched (decides nodes)
                    |
                    +--dispatch--> pbs_mom (compute node) --> Output
```

---

## 4. Commands

| Command | Purpose |
|---------|---------|
| `qsub` | Submit a batch job |
| `qsub -I` | Submit an interactive job |
| `qstat` | Monitor jobs and queues |
| `qdel` | Cancel (delete) a job |
| `qhold` | Place a hold on a job so it does not run |
| `qrls` | Release a held job |
| `qalter` | Modify the attributes of a job |
| `pbsnodes` | Inspect compute node status and hardware |
| `qmgr` | Manager interface to configure the infrastructure (nodes, queues, server) |

### Examples

```bash
qsub job.sh              # submit a batch job
qsub -I                  # start an interactive session
qstat                    # list jobs
qstat -Q                 # list queues
qdel <job_id>            # cancel a job
qhold <job_id>           # hold a job
qrls <job_id>            # release a held job
qalter -l walltime=02:00:00 <job_id>   # change an attribute
pbsnodes -a              # show all nodes
```

---

## 5. Job States

| State | Meaning |
|-------|---------|
| `Q` | Queued |
| `R` | Running |
| `H` | Held |
| `E` | Exiting |
| `F` | Finished |

> Note: `qstat -x` is needed to see finished (`F`) jobs, since they are removed from the default listing.

---

## 6. Built-in Environment Variables

| Variable | Description |
|----------|-------------|
| `$PBS_O_WORKDIR` | Directory from which `qsub` was run |
| `$PBS_JOBID` | Unique ID of the job |

### Sample job script

```bash
#!/bin/bash
#PBS -N sample_job
#PBS -l select=1:ncpus=2
#PBS -l walltime=00:10:00

cd $PBS_O_WORKDIR
echo "Job ID: $PBS_JOBID"
hostname
```

---

## 7. Register a Compute Node

```bash
qmgr -c "create node computenew"
```

Verify:

```bash
pbsnodes -a
```

---

## 8. Queue Management

### Queue Types

1. **Execution queue** : jobs in this queue are run on compute nodes.
2. **Router queue** : jobs are routed to other queues (destinations) based on defined criteria.

### Create an Execution Queue

```bash
qmgr -c "create queue <queue_name> queue_type=Execution"
qmgr -c "set queue <queue_name> enabled=True, started=True"
```

Example:

```bash
qmgr -c "create queue workq2 queue_type=Execution"
qmgr -c "set queue workq2 enabled=True, started=True"
qstat -Q
```

| Attribute | Meaning |
|-----------|---------|
| `enabled` | Queue accepts new job submissions |
| `started` | Jobs in the queue are eligible to be scheduled and run |

### Create a Router Queue

```bash
qmgr -c "create queue <queue_name> queue_type=Route"
```

---

## 9. Quick Reference

```bash
# Check server and queue configuration
qmgr -c "print server"
qstat -Q

# Check nodes
pbsnodes -a

# Submit and monitor
qsub job.sh
qstat -u $USER
```
