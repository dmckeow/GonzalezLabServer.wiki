# Using specific software

## TEammo
### 0. Prerequisites
- If you not used conda on the server before, do `module load conda` then `conda init` and log out and back in again
- Know how to create, edit, and save a text file on a linux system, using `vim` or a graphical terminal like VScode
- TEammo must be setup on your user
- Have [BUSCO installed](https://busco.ezlab.org/busco_userguide.html), you can make conda env with:
```{bash}
module load conda
conda create -n busco -c conda-forge -c bioconda busco
```
- Have [Seqkit installed](https://bioinf.shenwei.me/seqkit/download/), you can make conda env with:
```{bash}
module load conda
conda create -n seqkit -c conda-forge -c bioconda seqkit
```
- Know what BUSCO lineage to use for MCHelper - [select one here appropriate for your genome](https://busco.ezlab.org/list_of_lineages.html), and use only the first part before the `.` e.g. `diptera_odb10`
- The genome you wish work with must be on the server and accessible by you


### 1. Prepare the folders
The manual curation app, TEammo, requires a specific directory structure to work, so we will create that first.  

1. Set the variables according to your needs
- Change them in the code block below, then copy paste it into the terminal
- **Explanation of variables:**
    - `my_data_folder`: The folder that will contain all of your curation results, name it whatever you want
    - `species`: Species name for output files
    - `strain`: Strain name for output files
        - Use only letters, numbers, and - or _ or . in species and strain
        - Strain must be unique within your project, even between different species
    - `genome_fasta`: The full file path to your genome assembly
    - `busco_lineage`: The name of the lineage that MCHelper will use from BUSCO - see [Prerequisites](#0-prerequisites)

```{bash}
my_data_folder="full/path/to/teammo_data_folder"
species="D.melanogaster"
strain="A1"
genome_fasta="full/path/to/D.melanogaster_A1_genome.fasta"
busco_lineage="diptera_odb10"
```

- **Important**: These are **shell variables** which means that they are temporary, so if you logout they will no longer be set. You can refer to variable with a `$` in front of it e.g.: `echo $species`, will show you what that variable is set to.
  - Since this process is long, you will likely logout between the steps, so you will need to set these variables at the start of some steps. For convenience, you could save the previous code block into a file `variables_D.melanogaster_A1`, for example. Now instead of copy pasting the code block above, you can load it from this file with: 
```{bash}
source variables_D.melanogaster_A1
```

2. Copy and paste this code into your terminal to create the folders and fetch BUSCO lineage

```{bash}

mkdir -p ${my_data_folder} ${my_data_folder}/RM2_output ${my_data_folder}/MCH_output ${my_data_folder}/0_raw ${my_data_folder}/BUSCO_libs
mkdir -p "${my_data_folder}/0_raw/${species}/${strain}"
mkdir -p "${my_data_folder}/MCH_output/${species}/${strain}"
mkdir -p "${my_data_folder}/RM2_output/${species}/${strain}"

cp ${genome_fasta} ${my_data_folder}/0_raw/${species}/${strain}

module load conda
conda activate busco
merged_hmm=${my_data_folder}/BUSCO_libs/${busco_lineage}_ALL.hmm
if [ ! -f "$merged_hmm" ]; then
  echo "Getting busco lib ${busco_lineage}"
  busco --download ${busco_lineage}
  mv busco_downloads/lineages/${busco_lineage}/ ${my_data_folder}/BUSCO_libs/
  rm -fr busco_downloads/
  # The HMM profiles must be merged for MCHelper
  cat ${my_data_folder}/BUSCO_libs/${busco_lineage}/hmms/*.hmm > ${merged_hmm}
  rm -fr ${my_data_folder}/BUSCO_libs/${busco_lineage}
else
  echo "BUSCO lib already exists"
fi
```

### 2. Run RepeatModeler
Now you will run [RepeatModeler2](https://www.pnas.org/doi/10.1073/pnas.1921046117), a package that will generate the TE library.  

- Ensure that your shell variables are set before running this step [as in Step 1.1](#1-prepare-the-folders)

- **If you already have a RepeatModeler library**, copy your library fasta to the TEammo folder, then skip to [Step 3](#3-run-mchelper-and-teaid): 

```{bash}
# Replace path/to/my/library_fasta_file with your actual file path

cp path/to/my/library_fasta_file ${my_data_folder}/RM2_output/${species}/${strain}/${species}_${strain}-families.fa
```

1. Create a bash script file called `repeatmodeler.sh` and copy paste the following into it:

```{bash}
#!/bin/bash

#SBATCH --mem-per-cpu=4GB
#SBATCH --cpus-per-task=16
#SBATCH --partition=long

THREADS="${SLURM_CPUS_PER_TASK:-8}"
echo "Using ${THREADS} cores"

# Parse command-line options
while getopts ":g:n:l:h" option; do
    case "${option}" in
        g) genome_fasta=${OPTARG} ;;
        n) genome_name=${OPTARG} ;;
        l) library=${OPTARG} ;;
        h) echo "Usage: $0 -g genome.fa -n genome_name [-l library]"; exit 0 ;;
        \?) echo "Invalid option: -$OPTARG"; exit 1 ;;
        :) echo "Option -$OPTARG requires an argument."; exit 1 ;;
    esac
done

# Loads the TEtools software that contains repeatmodeler2
module load Dfam_TEtools/1.94

# BuildDatabase for RepeatModeler2
dfam-tetools.sh -- /opt/RepeatModeler/BuildDatabase -name "${genome_name}" "${genome_fasta}"

# Run RepeatModeler2
repeatmodeler_cmd="/opt/RepeatModeler/RepeatModeler -database ${genome_name} -threads ${THREADS} -LTRStruct"

# Run RepeatModeler via dfam-tetools.sh, optionally with --library
if [[ -n "${library}" ]]; then
    echo "Running with library specified"
    dfam-tetools.sh --library "${library}" -- ${repeatmodeler_cmd}
else
    echo "Running with default library path in tetools"
    dfam-tetools.sh -- ${repeatmodeler_cmd}
fi
```

2. Run the script to run RepeatModeler2
- `sbatch` means we are using the SLURM job management system
- the commandline arguments `-g` and `-n` allow us to pass different genome fasta and names to the script without having to manually edit the script
- `--chdir` is a special sbatch option that set the working directory to another folder - here it means that the repeatmodeler2 outputs will go where TEammo expects them

```{bash}
sbatch --chdir ${my_data_folder}/RM2_output/${species}/${strain} repeatmodeler.sh -g ${genome_fasta} -n ${species}_${strain}
```

3. Check your job
- Depending on the genome/TE library size/complexity, this job may take hours to a few days
- Using `sbatch` means the job will be running in the slurm system, so use `squeue` to check it
- You you will see that your job has a unique job id to identify it, and that its status indicates that it is running

```{bash}
squeue
```

### 3. Run MCHelper and TEAid
Next you will run [MCHelper](https://pubmed.ncbi.nlm.nih.gov/39653419/). MCHelper is an automatic curation tool that will improve the RepeatModeler TE library. The MCHelper workflow includes [TEAid](https://github.com/clemgoub/TE-Aid), which will also be run to generate the figures for manual inspection with TEammo.

- Ensure that your shell variables are set before running this step [as in Step 1.1](#1-prepare-the-folders)

1. Create a bash script file called `mchelper.sh` and copy paste the following into it:

```{bash}
#!/bin/bash

#SBATCH --mem-per-cpu=6GB
#SBATCH --cpus-per-task=8
#SBATCH --partition=long

eval "$(conda shell.bash hook)"

THREADS="${SLURM_CPUS_PER_TASK}"
echo "Using ${THREADS} cores"

# Parse command-line options
while getopts ":s:n:l:g:b:h" option; do
    case "${option}" in
        s) species=${OPTARG} ;;
        n) strain=${OPTARG} ;;
        l) library=${OPTARG} ;;
        g) genome=${OPTARG} ;;
        b) BUSCO=${OPTARG} ;;
        h) echo "Usage: sbatch script.sh -s <species> -n <strain> -l <library.fa> -g <genome.fa> -b <BUSCO.hmm>"; exit 0 ;;
        \?) echo "Invalid option: -$OPTARG"; exit 1 ;;
        :) echo "Option -$OPTARG requires an argument."; exit 1 ;;
    esac
done

if [[ -z "$species" || -z "$strain" || -z "$library" || -z "$genome" || -z "$BUSCO" ]]; then
    echo "Error: All options -s, -n, -l, -g, and -b must be provided."
    exit 1
fi

# Prepare the clean library
clean_lib=$(echo $PWD"/"$strain"-clean_families.fa")
if [ ! -f "$clean_lib" ]; then
    echo "Making clean library for MCHelper input"
    conda activate seqkit
    awk '/^>/' $library | \
    awk '!/Satellite|Simple_repeat|tRNA|rRNA|Retroposon|snRNA|scRNA/' $library | \
    sed 's/^>//g' | \
    seqkit grep --threads $THREADS -n -f - $library > $clean_lib
fi

# Run MCHelper

conda activate MCHelper

python3 ~/TEammo/mchelper-ats/MCHelper.py \
-r A  \
-a F \
--input_type fasta \
-l $clean_lib \
-g $genome \
-b $BUSCO \
-o . \
-c 1 \
-t $THREADS \
-v Y > mchelper_automatic.log


if [ ! -f ./curated_sequences_NR.fa ]; then
    echo "No auto curated library from MCHelper found in parent directory:"
    echo "Perhaps the first MCHelper step failed"
    exit 1
fi

# Run TEAid
echo "Running the TEaid step"

mkdir -p 1_MI_MCH
cd 1_MI_MCH

conda activate MCHelper
python3 ~/TEammo/mchelper-ats/MCHelper.py \
-r T \
--input_type fasta \
-l ../curated_sequences_NR.fa \
-g $genome \
-o . \
-t $THREADS \
-v Y > ../mchelper_manual.log

```

2. Copy the following code block into the terminal to run the MCHelper and TEaid script

- This script has more commandline arguments than for the repeatmodeler step
- This is functionally one line of code - `\` at the end allows us to split it over multiple lines for better readability

```{bash}
sbatch --chdir ${my_data_folder}/MCH_output/${species}/${strain} mchelper.sh \
-s ${species} \
-n ${strain} \
-g ${genome_fasta} \
-l ${my_data_folder}/RM2_output/${species}/${strain}/${species}_${strain}-families.fa \
-b ${my_data_folder}/BUSCO_libs/${busco_lineage}_ALL.hmm
```

3. Check your job as before with `squeue`
- Depending on the genome/TE library size/complexity, this job may take hours to a few days
- Also check the slurm-job id.out file in the job working directory to make sure there were no errors!

- Ensure that your shell variables are set before running this step [as in Step 1.1](#1-prepare-the-folders)

### 4. Launch TEammo
Now that you have generated an initial TE library with RepeatModeler2, automatically curated it with MCHelper, and generated the necessary figures with TEaid, you are ready to begin manual inspection with TEammo.  

1. Login with port forwarding
  - If multiple users use the same port then it will not work. This example uses 3001, but you may need to use a different port - please use the port assigned to you:

```{bash}
ssh -L 3001:localhost:3001 <username>@161.111.135.76
```

2. Navigate to the TEammo folder and start the app

```{bash}
cd ~/TEammo

# The following is to link a new dataset with TEammo
rm -f data
ln -s $my_data_folder data

srun --cpus-per-task=8 --pty bash
Rscript TEammo_app.R > teammo.log 2>&1 &
```
- You will see log output as the app loads and when it is done e.g. `Listening on http://0.0.0.0:3001`. Click the link or copy it into your browser
- You can see the app's log messages with `cat teammo.log`
- Please change `Number of cores` to 8 if it is not

3. Manually curate your transposons!
- If the app stops responding, check your terminal - you will likely just need to log back in
  - On a basic terminal you will likely have to repeat steps 1-2, but with [VScode](https://code.visualstudio.com/) you can just log back in
- To stop the app running do:

```{bash}
fg
# Then do ^C (control-c)
```