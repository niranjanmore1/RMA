# OpenPBS Installation Guide (Source Build, Single Node)

Based on the official OpenPBS build procedure (`INSTALL` in the [openpbs/openpbs](https://github.com/openpbs/openpbs) repository), with a custom install prefix of `/pbsdir`.

| Item | Value |
|------|-------|
| Host | `pbs` |
| Admin user | `admin1` |
| Source | `https://github.com/openpbs/openpbs` (master branch) |
| Install prefix | `/pbsdir` (official default is `/opt/pbs`) |
| Setup type | Single node: server, scheduler, comm and MoM on one host |

> **Note:** Every path below uses `/pbsdir`. If you build with the default prefix, replace `/pbsdir` with `/opt/pbs`.

---

## 1. Install Build Dependencies

```bash
sudo apt update
sudo apt install -y gcc make libtool libhwloc-dev libx11-dev libxt-dev \
  libedit-dev libical-dev ncurses-dev perl postgresql-server-dev-all \
  postgresql-contrib python3-dev tcl-dev tk-dev swig libexpat-dev \
  libssl-dev libxext-dev libxft-dev autoconf automake g++ libcjson-dev
```

## 2. Install Runtime Dependencies

```bash
sudo apt install -y expat libedit2 postgresql python3 postgresql-contrib \
  sendmail-bin tcl tk libical3
```

## 3. Create the Install Directory

```bash
sudo mkdir /pbsdir
sudo chown "$USER":"$USER" /pbsdir
```

> `chmod 777 /pbsdir` also works for a lab, but `chown` to your user is safer.

## 4. Download and Extract the Source

```bash
cd /pbsdir
wget https://github.com/openpbs/openpbs/archive/refs/heads/master.tar.gz
tar -zxvf master.tar.gz
```

This creates `/pbsdir/openpbs-master/`.

## 5. Generate the Build System and Configure

```bash
cd /pbsdir/openpbs-master
./autogen.sh
./configure --prefix=/pbsdir
```

## 6. Compile and Install

Run `make` **inside the source directory** (`/pbsdir/openpbs-master`), where the `Makefile` was generated.

```bash
cd /pbsdir/openpbs-master
make -j"$(nproc)"
sudo make install
```

## 7. Run the Post-Install Script

The script lives under the install prefix, not under `/opt/pbs`:

```bash
sudo /pbsdir/libexec/pbs_postinstall
```

It creates `/etc/pbs.conf`, sets up `PBS_HOME`, installs the init script and sets file permissions.

> The copy in `openpbs-master/src/cmds/scripts/` is the source template. Always run the installed copy under `/pbsdir/libexec/`.

## 8. Fix Setuid Permissions

`pbs_iff` and `pbs_rcp` must be owned by root with the setuid bit, otherwise client commands such as `qstat` fail to authenticate.

```bash
sudo chmod 4755 /pbsdir/sbin/pbs_iff /pbsdir/sbin/pbs_rcp
ls -l /pbsdir/sbin/pbs_iff /pbsdir/sbin/pbs_rcp
```

Expected: `-rwsr-xr-x 1 root root ...` (note the `s`).

## 9. Configure `/etc/pbs.conf`

```bash
cat /etc/pbs.conf
sudo sed -i 's/^PBS_START_MOM=0/PBS_START_MOM=1/' /etc/pbs.conf
cat /etc/pbs.conf
```

Expected values for a single-node setup:

```ini
PBS_EXEC=/pbsdir
PBS_SERVER=pbs
PBS_START_SERVER=1
PBS_START_SCHED=1
PBS_START_COMM=1
PBS_START_MOM=1
PBS_HOME=/var/spool/pbs
PBS_CORE_LIMIT=unlimited
PBS_SCP=/usr/bin/scp
```

## 10. Start PBS

```bash
sudo /etc/init.d/pbs start
```

## 11. Load the PBS Environment

```bash
source /etc/profile.d/pbs.sh
```

If that file is missing:

```bash
export PATH=/pbsdir/bin:/pbsdir/sbin:$PATH
```

To make it permanent:

```bash
echo 'export PATH=/pbsdir/bin:/pbsdir/sbin:$PATH' >> ~/.bashrc
```

---

## 12. Verify the Installation

```bash
sudo /etc/init.d/pbs status
qstat -B
pbsnodes -a
```

| Check | Expected |
|-------|----------|
| `pbs status` | `pbs_server`, `pbs_sched`, `pbs_comm`, `pbs_mom` running |
| `qstat -B` | Server `pbs` with status `Active` |
| `pbsnodes -a` | Node `pbs` with `state = free` |

### Submit a Test Job (as a normal user, not root)

```bash
cd ~
echo "hostname; date" | qsub
sleep 5
qstat -x
cat ~/STDIN.o*
```

The installation is complete when the job state is `F` (finished) and `STDIN.o<jobid>` shows the hostname and date.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `sudo: /opt/pbs/libexec/pbs_postinstall: command not found` | Prefix is `/pbsdir`. Run `sudo /pbsdir/libexec/pbs_postinstall`. |
| `make: *** No targets specified and no makefile found` | Run `make` inside `/pbsdir/openpbs-master`, not `/pbsdir`. |
| `qstat: command not found` | `export PATH=/pbsdir/bin:/pbsdir/sbin:$PATH` |
| `qstat` fails with authentication / `pbs_iff` error | `sudo chmod 4755 /pbsdir/sbin/pbs_iff /pbsdir/sbin/pbs_rcp` |
| Node shows `state = down` | Check `PBS_START_MOM=1` in `/etc/pbs.conf`, then `sudo /etc/init.d/pbs restart` |
| Job stuck in `Q` | `qmgr -c "set server scheduling=true"`, then check `pbsnodes -a` |
| Daemons not starting | Check logs in `/var/spool/pbs/server_logs/` and `/var/spool/pbs/mom_logs/` |

## Useful Commands

```bash
sudo /etc/init.d/pbs start|stop|restart|status
qstat -a            # list jobs
qstat -Qf           # queue details
qmgr -c "print server"   # dump server configuration
pbsnodes -a         # node status
qdel <jobid>        # delete a job
```
