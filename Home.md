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
/ssdraid0 | Scratch storage | 21 TB | 3 TB | No backup policy
/ | Admin, common software | 7 TB | N/A | TBD

### Storage usage

- **Home**. As a user, your home is in `/hddraid5/<user name>` i.e. `/hddraid5/dmckeown`. This where you arrive when you login, and is your working space, and where you will keep all of your files.
- **Scratch**. In addition, you have a folder in the scratch storage in `/ssdraid0/<user name>` i.e. `/ssdraid0/dmckeown`. This is a smaller volume than home (see above) and is intended for temporary data.

**An example of good storage usage**:  
1. Run a workflow using scratch as the working directory
2. Transfer final result files to home directory (i.e. the workflow outputs to be kept long term)
3. Delete the remaining workflow outputs from scratch

- For example, this sbatch submissino script can achieve all of this:
  - Note how the sbatch option `--chdir` allows us to easily use the scratch drive as the workdir
  - After the workflow is confirmed as done, and the final result is good, you can delete the workdir later: `rm -fr /ssdraid0/dmckeown/<slurm job id>`

```{bash}
#!/bin/bash

#SBATCH --time=00-02:00:00
#SBATCH --mem=40GB
#SBATCH --cpus-per-task=8
#SBATCH --partition=normal
#SBATCH --chdir=/ssdraid0/dmckeown

# In this example we run in a subdirectory in scratch, named after the unique slurm job id
mkdir $SLURM_JOB_ID
cd $SLURM_JOB_ID

# Run some command or tool that generates output
echo "Praise the" > temporary_file1.txt
sed 's/ the/ the slurm!/g' temporary_file1.txt > final_output.txt

# Copy the final result to your home directory
cp final_output.txt /hddraid5/dmckeown/projects/praise_project/

```


It is important to be aware of your storage usage, and to avoid keeping large amounts of data that you do not need, such as publically available data, or intermediate outputs from software.
  - You can check your home storage usage with `quota -s` ("space" is your current storage used)
  - You can check your scratch storage with `du -sh /hddraid5/<user name>`

## Transfer
You can use SSH protocol or SFTP (SSH File Transfer Protocol) using clients such as *scp, rsync, wget, ftp*

# Software
You can access software by loading them using module commands. Only a small set of widely used software will be available through this system. Each user is free to create conda environments and install R packages for themselves. 

* List software available: `module avail`
* Get help for software: `module spider conda/25.5.1`
* Load software: `module load conda/25.5.1`

## RepeatModeler2 usage
- RM2 is available through a module of [TEtools](https://github.com/Dfam-consortium/TETools), an apptainer container that includes everything to run RepeatModeler2
- `dfam-tetools.sh` is a wrapper script that you can use to use the container. The container `dfam-tetools-latest.sif` is also available through the module, but the wrapper is easier to use.
- When using commands through the wrapper script, you must provide the path to software in the container e.g. `/opt/RepeatModeler/RepeatModeler` not just `RepeatModeler`

**Example use of RM2 via this module for beginners:**

1. Create a script bash file with `touch` and open it to edit with `vim`
```{bash}
touch repeatmodeler.sh
vim repeatmodeler.sh
```

2. With the file open in `vim` press i, then paste the following code block into the document:

```{bash}

#!/bin/bash

#SBATCH --mem-per-cpu=4GB
#SBATCH --cpus-per-task=16
#SBATCH --partition=long

# Set the inputs
genome_name="example_genome"
genome_fasta="path/to/example_genome.fasta"

# Load the Repeatmodeler2 software
module load Dfam_TEtools/1.94

# Build the database of your genome for RepeatModeler to use
dfam-tetools.sh -- /opt/RepeatModeler/BuildDatabase -name ${genome_name} ${genome_fasta}

# Run RepeatModeler
dfam-tetools.sh -- /opt/RepeatModeler/RepeatModeler -database ${genome_name} -threads ${SLURM_CPUS_PER_TASK} -LTRStruct

```

3. Using arrow keys, navigate to the `Set the inputs` and change them to your genome name and genome fasta path
- Manually editing a script each time you want to run a different genome is inefficient - how could you run this script for different genomes without having to do this? **Hint**: Coding scripts can accept variables from arguments through the commandline

4. Press escape, then type :wq, to save and exit the file

5. Run the script

```{bash}
sbatch repeatmodeler.sh
```

6. Check your job
- Using `sbatch` means the job will be running in the slurm system, so use `squeue` to check it

## TEammo usage
- TEammo is not available system wide - please ask if you need it installed and setup for you

1. Login with port forwarding
  - If multiple users use the same port then it will not work. This example uses 3001, but you may need to use a different port - please use the port assigned to you:

```{bash}
ssh -L 3001:localhost:3001 <username>@161.111.135.76
```

2. Navigate to the TEammo folder and start the app

```{bash}
cd ~/TEammo
srun --cpus-per-task=8 --pty bash
Rscript TEammo_app.R > teammo.log 2>&1 &
```
- You will see log output as the app loads and when it is done e.g. `Listening on http://0.0.0.0:3001`. Click the link or copy it into your browser
- You can see the app's log messages with `cat teammo.log`

3. Manually curate your transposons!
- If the app stops responding, check your terminal - you will likely just need to log back in
  - On a basic terminal you will likely have to repeat steps 1-2, but with VScode you can just log back in
- To stop the app running do:

```{bash}
fg
# Then do ^C (control-c)
```

# Submitting jobs
Everything is done by submitting jobs to the workload manager [slurm](https://slurm.schedmd.com/).

## 1. Write a script
Here we have a simple standalone script (e.g. myscript.sh)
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

echo "Praise the slurm!"

```

## 3. Launch your job

```{bash}
sbatch myscript.sh
```

Note: There are [other ways](#other-ways-to-submit-jobs) to configure your scripts and slurm parameters

## 4. Follow your job

```{bash}
squeue
```

## 5. Check the result of your job
As long as you see your job in `squeue` then it is either still running or waiting to run. The output of the script (standard output and standard error) is live written. Default output file is `slurm-[jobid].out` in your working directory.

## Best practices for cluster usage
* Remember that we are 1 node - all jobs share 773 GB memory and 128 CPUs
* If you have requested time or resources above system limits, the job will stay pending in the queue (with a message indicating why) - do `scancel <jobid>` to cancel the job

### Interactive use
Any job you launch on the terminal uses the same resources as jobs. So if I do...

```{bash}
dmckeown@slurm:~$ bowtie2 -x hg19 -1 sample_R1.fq.gz -2 sample_R2.fq.gz -S sample_hg19.sam
```

...then the job will run without slurm monitoring the resource usage. This is bad practice because doing this can "jump the queue" and deny queued jobs their resources. Instead, you can run things in the terminal using `srun`:

To run a single task:
```{bash}
# To run a single task
srun --mem=4GB bowtie2 -x hg19 -1 sample_R1.fq.gz -2 sample_R2.fq.gz -S sample_hg19.sam
```

Or to run an interactive session in which you can run multiple tasks:

```{bash}
# Active the srun - you must specify your environment
srun --mem=4GB --pty bash

# Now the srun is active in your terminal, any commands will use the srun resources
bowtie2 -x hg19 -1 sample_R1.fq.gz -2 sample_R2.fq.gz -S sample_hg19.sam
bowtie2 -x hg10 -1 sample_R1.fq.gz -2 sample_R2.fq.gz -S sample_hg10.sam
```
This works for other environments too, e.g. for R you would do:

```{bash}
module load R/4.5.1
srun --mem=4GB --pty R

# Now you are in an interactive R session within srun!
```

Like sbatch, you should specify `--mem` and `cpus-per-tasks` (the default resources are small at 2 GB per CPU and 1 CPU)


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


### Other ways to submit jobs
It can be desirable to avoid putting the slurm settings hardcoded in your scripts, so instead you can do

#### As arguments to sbatch
Instead of hardcoding them in the script, you can just pass the options as arguments in the command line. Be sure to save what parameters you used somehwere!

1. Write your script (e.g. myscript.sh)

```{bash}
#!/bin/bash

bowtie2 -x hg19 -1 sample_R1.fq.gz -2 sample_R2.fq.gz -S sample_hg19.sam

echo "Praise the slurm!"

```
2. Launch your job with slurm options as arguments to sbatch

```{bash}
sbatch --time=00-02:00:00 --mem=40GB --cpus-per-task=8 --partition=normal myscript.sh
```
* Note that you can provide options this way even if they are also provided in the script itself - the command line argument will override the setting in the script

#### Through a standalone sbatch script
This way you hardcode your sbatch options in a dedicated script. This way you have your parameters recorded

1. Write your script (e.g. myscript.sh)

```{bash}
#!/bin/bash

bowtie2 -x hg19 -1 sample_R1.fq.gz -2 sample_R2.fq.gz -S sample_hg19.sam

echo "Praise the slurm!"

```
2. Write your sbatch script (e.g. mysbatch.sbs)

```{bash}
#!/bin/bash

#SBATCH --time=00-02:00:00
#SBATCH --mem=40GB
#SBATCH --cpus-per-task=8
#SBATCH --partition=normal

srun myscript.sh 

```
* `srun` is the single task companion to `sbatch` - here it ensures your script uses the resources specified by sbatch
* `srun` itself can take the same options as `sbatch` and be used to change resources between different steps of a workflow

3. Launch your job with slurm options as arguments to sbatch

```{bash}
sbatch mysbatch.sbs
```
* Note that you can also override settings in the script by providing them on the commandline

#### SLURM tips from elsewhere
* [Use SLURM efficiently](https://abims-sbr.gitlab.io/cluster/doc/slurm/slurm_efficiency/)
* [Advanced SLURM usage](https://abims-sbr.gitlab.io/cluster/doc/slurm/slurm_advanced_guide/)

# Troubleshooting
## Known issues

### No modules when ssh with a non-login session
Editors such as VScode will not have `modules` in the path because they connect via ssh using a non-login session, so the /etc/profile is not loaded. You can find the solution to this here: https://github.com/microsoft/vscode-remote-release/issues/1671



# Support

Submit support requests as an issue at https://github.com/dmckeow/GonzalezLabServer/issues
