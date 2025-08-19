Welcome to the GonzalezLabServer wiki!

# Request an account

Email d.mckeown@csic.es
If you have a username preference, let us know!

# How to login

Access: SSH
Server: 161.111.135.76

```{bash}
ssh <username>@161.111.135.76
```

# Cluster description

## Hardware
Last update: 19/08/2025

To check:
```{bash}
sinfo -o "%P %D %c %m"
```

| NODES | CPUS | MEMORY
--- | --- | ---|
1 | 128 | 773 GB

# Data

## Storage
The Gonzalez lab Cluster is currently a single node system with several storage volumes.

Volume | Usage | Total size | Quota per user | Backup policy
--- | --- | --- | --- | ---
/hddraid5 | User homes, main working space | 66 TB | TBD | TBD
/ssdraid0 | ??? | 21 TB | TBD | TBD
/ | Admin, common software | 7 TB | N/A | TBD

## Transfer
You can use SSH protocol or SFTP (SSH File Transfer Protocol) using clients such as *scp, rsync, wget, ftp*

# Software
You can access software by loading them using module commands. Only a small set of widely used software will be available through this system. Each user is free to create conda environments and install R packages for themselves

* List software available: `module avail`
* Get help for software: `module spider conda/25.5.1`
* Load software: `module load conda/25.5.1`

# Submitting jobs
Everything is done by submitting jobs to the workload manager [slurm](https://slurm.schedmd.com/).

## 1. Write a script
Here we have a simple standalone script
```{bash}
#!/bin/bash

bowtie2 -x hg19 -1 sample_R1.fq.gz -2 sample_R2.fq.gz -S sample_hg19.sam

echo "Praise the slurm!"

```

## 2. Add slurm requirements
To submit this script to slurm, we must specify some options to appease slurm. In the script they must go at the beginning of the script, but after the shebang (`#!/bin/bash`)

```{bash}
#!/bin/bash

#SBATCH --time=00-02:00:00
#SBATCH --mem=40GB
#SBATCH --cpus-per-task=8
#SBATCH --partition=normal

bowtie2 -x hg19 -1 sample_R1.fq.gz -2 sample_R2.fq.gz -S sample_hg19.sam

echo "Enjoy slurm ! It's highly addictive."

```

## 3. Launch your job

```{bash}
sbatch myscript.sh
```

## 4. Follow your job

```{bash}
squeue
```

## 5. Check the result of your job
As long as you see your job in `squeue` then it is either still running or waiting to run. The output of the script (standard output and standard error) is live written. Default output file is `slurm-[jobid].out` in your working directory.

## Best practices for cluster usage
* Remember that we are 1 node - all jobs share 773 GB memory and 128 CPUs
* If you have requested time or resources above system limits, the job will stay pending in the queue (with a message indicating why) - do `scancel <jobid>` to cancel the job

### Other useful slurm commands
Information on my jobs: `squeue -u $USER`  
Information on running job: `scontrol show job <jobid>`  
Delete a job: `scancel <jobid>`  
See what job partitions are available: `sinfo`  

### Slurm options that should always be used
* Use `sinfo` and review the partition time limits when setting `--time` and `--partition` - use a time limit that is appropriate for your jobs
* Consider the memory and cpu resources of the cluster and request what you need when setting `--cpus-per-task` and `--mem`/`--mem-per-cpu`

| Option | Description |
|--------|-------------|
| `--time=00-01:00:00` | Limit run time `"days-hours:minutes:seconds"` (default = max partition time) |
| `--partition=normal` | Select partition (default = short)<br>**Partitions:** <br> short (job ≤ 24 hours) (default) <br> normal (job ≤ 7 days) <br> long (job ≤ 30 days) <br> marathon (job ≤ 60 days) |
| `--cpus-per-task=N` | Number of CPUS per job requested (default = 1) |
| `--mem=2GB` <br> `--mem-per-cpu=2GB` | Amount of real memory (default = 2GB/cpu) |

### Slurm options that you might find useful

| Option | Description |
|--------|-------------|
| `--account=yourusername` | Specify the user |
| `--job-name=demojob` | Job name |
| `--output=slurm-%j.out` | Specify output file (stdout and stderr, default = `slurm-[jobid].out`) |
| `--error=slurm-%j.err` | Specify error file (stderr, default = `slurm-[jobid].err`) |
| `--chdir=/path/` | Working directory (default = submission directory) |
| `--mail-user=email@address` <br> `--mail-type=ALL` | Send mail on job events (NONE, BEGIN, END, FAIL, ALL) |


 ### Slurm options that are less frequently used

| Option | Description |
|--------|-------------|
| `--qos=big` | Specify the quality of service (default = normal). The default will be sufficient for most jobs. <br> **Remember that the server has 755 GB and 128 CPUs** <br> **QoS available:** <br> normal ( ≤ 32 CPUs, ≤ 128G mem per job) (default) <br> big ( ≤ 64 CPUs, ≤ 256G mem per job) |


# Troubleshooting
## Known issues

### No modules when ssh with a non-login session
Editors such as VScode will not have `modules` in the path because they connect via ssh using a non-login session, so the /etc/profile is not loaded. You can find the solution to this here: https://github.com/microsoft/vscode-remote-release/issues/1671



# Support

Submit support requests as an issue at https://github.com/dmckeow/GonzalezLabServer/issues
