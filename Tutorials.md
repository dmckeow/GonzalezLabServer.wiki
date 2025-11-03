# Using specific software

## TEammo
### 0. Prerequisites
Before beginning, do the following:  
- If you not used conda on the server before, do `module load conda` then `conda init` and log out and back in again
- Know how to create, edit, and save a text file on a linux system, using `vim` or a graphical terminal like VScode
- TEammo must be setup on your user - ask if you need this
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
- Have your genome assembly fasta files somewhere on the server
- In your project folder (where you will do everything in this tutorial), do: 
```{bash}
git clone https://github.com/dmckeow/GonzalezLabServer.git
chmod +x GonzalezLabServer/tutorials/scripts/*
```


### 1. Prepare the folders
The manual curation app, TEammo, requires a specific directory structure to work, so we will create that first.  

1. Set the variables for your genome
- **Explanation of variables:**
    - `my_data_folder`: The folder for your results. Keep it the same for all genomes for simplicity
    - `species`: Species name for output files
    - `strain`: Strain name for output files
        - Use only letters, numbers, and - or _ or . in species and strain
        - Strain must be unique within your project, even between different species
    - `genome_fasta`: The full file path to your genome assembly
    - `busco_lineage`: The name of the lineage that MCHelper will use from BUSCO - see [Prerequisites](#0-prerequisites)

- Copy the following into a plain text file on the server, e.g. `variables_D.melanogaster_A1`, and change the variables to suit your genome:

```{bash}
my_data_folder="/full/path/to/teammo_data_folder"
species="D.melanogaster"
strain="A1"
genome_fasta="/full/path/to/D.melanogaster_A1_genome.fasta"
busco_lineage="diptera_odb10"

```
- Next, activate the variables:

```{bash}
source variables_D.melanogaster_A1
```

- If you do `echo $species` you should see your species, indicating that the variable is active

2. Copy and paste this code into your terminal to create the folders and fetch BUSCO lineage

```{bash}
bash GonzalezLabServer/tutorials/scripts/prep_teammo.sh
```

### 2. Run RepeatModeler
Now you will run [RepeatModeler2](https://www.pnas.org/doi/10.1073/pnas.1921046117), a package that will generate the TE library.  

- **If you already have a RepeatModeler library**, copy your library fasta to the TEammo folder, then skip to [Step 3](#3-run-mchelper-and-teaid): 

```{bash}
# Replace path/to/my/library_fasta_file with your actual file path

cp path/to/my/library_fasta_file ${my_data_folder}/RM2_output/${species}/${strain}/${species}_${strain}-families.fa
```

1. Run the script to run RepeatModeler2
- the commandline arguments `-g` and `-n` allow us to pass different genome fasta and names to the script without having to manually edit the script
- `--chdir` is a special sbatch option that set the working directory to another folder - here it means that the repeatmodeler2 outputs will go where TEammo expects them

- **Remember** to set the variables for your genome before runnning this - e.g. `source variables_D.melanogaster_A1`

```{bash}
sbatch --chdir ${my_data_folder}/RM2_output/${species}/${strain} GonzalezLabServer/tutorials/scripts/repeatmodeler.sh -g ${genome_fasta} -n ${species}_${strain}
```

2. Check your job
- Depending on the genome/TE library size/complexity, this job may take hours to a few days
- Using `sbatch` means the job will be running in the slurm system, so to check it do:
```{bash}
squeue
```
- You you will see that your job has a unique job id to identify it, and that its status indicates that it is running
- When you can no longer see your job, it has finished. Next, check the job log file in `${my_data_folder}/RM2_output/${species}/${strain}`


3. Repeat from [Step 1.1](#1-prepare-the-folders) to here for each genome
- **Wait for RepeatModeler to have completed before continuing onto the next step**

---

### 3. Run MCHelper and TEAid
- **RepeatModeler must have completed before continuing**
Next you will run [MCHelper](https://pubmed.ncbi.nlm.nih.gov/39653419/). MCHelper is an automatic curation tool that will improve the RepeatModeler TE library. The MCHelper workflow includes [TEAid](https://github.com/clemgoub/TE-Aid), which will also be run to generate the figures for manual inspection with TEammo.


2. Copy the following code block into the terminal to run MCHelper and TEaid

- **Remember** to set the variables for your genome before runnning this - e.g. `source variables_D.melanogaster_A1`

```{bash}
cd ${my_data_folder}/MCH_output/${species}/${strain}

sbatch GonzalezLabServer/tutorials/scripts/mchelper.sh \
-s ${species} \
-n ${strain} \
-g ${genome_fasta} \
-l ${my_data_folder}/RM2_output/${species}/${strain}/${species}_${strain}-families.fa \
-b ${my_data_folder}/BUSCO_libs/${busco_lineage}_ALL.hmm

cd - # Make sure you cd back to your starting dir
```

3. Check your job as before with `squeue`
- Depending on the genome/TE library size/complexity, this job may take hours to a few days
- Also check the slurm-job id.out file in the job working directory to make sure there were no errors!
- Check in `${my_data_folder}/MCH_output/${species}/${strain}` - the log files `mchelper_automatic.log` and `1_MI_MCH/mchelper_manual.log` should say that MCHelper/TEaid ran successfully

4. Repeat from [Step 3.1](#3-run-mchelper-and-teaid) to here for each genome

- **Wait for MCHelper/TEaid to have completed before continuing onto the next step**

---

### 4. Manual TE curation with TEammo
- **MCHelper/TEaid must have completed before continuing**
Now that you have generated an initial TE library with RepeatModeler2, automatically curated it with MCHelper, and generated the necessary figures with TEaid, you are ready to begin manual inspection with TEammo.  

1. Login with port forwarding
  - If multiple users use the same port then it will not work. This example uses 3001, but you may need to use a different port - please use the port assigned to you:

```{bash}
ssh -L 3001:localhost:3001 <username>@161.111.135.76
```

2. Link data to TEammo
- Skip if already linked
- Use this to change datasets also
- Replace `<my_data_folder>` with your path - use `$my_data_folder` from before

```{bash}
cd ~/TEammo
rm -f data
ln -s <my_data_folder> data
```

2. Navigate to the TEammo folder and start the app

```{bash}
cd ~/TEammo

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

## Comparing TE libraries

- From https://github.com/dmckeow/mctrials.git - lib_compare.qmd

### 0. Prerequisites

- Make conda env for blast
```{bash}
module load conda
conda create -n blast -c conda-forge -c bioconda blast
```

- Get this repo if you haven't before:

```{bash}
git clone https://github.com/dmckeow/GonzalezLabServer.git
chmod +x GonzalezLabServer/tutorials/scripts/*
```

### 1. Run blast library comparison between your two libraries

- Load the variable for the genome whose TE library to compare
- It is the same as before for running RepeatModeler and MCHelper, but with the extra variables:
  - `auto_mchelper_lib` **Copy the code from the example and it will automatically be set**
  - `lib1` - Full path to final TE library - your library
  - `lib2` - Full path to other final TE library to compare to
  - `curator1` - Meaningful name for `lib1`
  - `curator2` - Meaningful name for `lib2`
- See `GonzalezLabServer/bash_vars_Dpla` for examples

```{bash}
# This is example variable file
source GonzalezLabServer/bash_vars_Dpla
```

```{bash}
conda activate blast

GonzalezLabServer/tutorials/scripts/lib_compare2.sh \
${lib1} \
${curator1} \
${lib2} \
${curator2} \
${species} \
${strain} \
${auto_mchelper_lib}

```


### Load and overall comparisons

```{r}
#| output: false
source("GonzalezLabServer/tutorials/scripts/mccompare_functions.R")

library(plotly)
library(dplyr)
library(ggplot2)
library(Biostrings)
library(tidyr)
library(seqinr)
library(patchwork)
library(forcats)
library(gt)

# Color schemes

palette_seq_match <- c(
  "Missing from lib1" = "black",                     
  "Missing from lib2" = "grey50",                  
  "Present, <70" = RColorBrewer::brewer.pal(2, "YlGn")[2],
  "Present, 70" = RColorBrewer::brewer.pal(3, "YlGn")[3],
  "Present, 80" = RColorBrewer::brewer.pal(4, "YlGn")[4],
  "Perfect, 95-100" = RColorBrewer::brewer.pal(5, "YlGn")[5]
)

# Load the TE classifications
teClassification <- read.table("GonzalezLabServer/tutorials/orozco_classification-2024_mchelper.csv", sep = ";", header = TRUE)
teClassification <- teClassification %>%
  mutate(AppName = paste(Class, Order, Superfamily, sep ="/") %>% sub("/$", "", .) %>% sub("/$", "", .))
teClassification <- rbind(
  teClassification
  , c("", "Unclassified", "", "Unclassified")
)

```

### Load BLAST results and plot comparison

- Here we plot the outputs from `lib_compare2.sh`

- In R, set varaibles for your comparison:
```{r}
species <- "D.planitibia"
strain <- "NA2"
comparison <- "Dean_vs_Marta"
```

- Plot the comparison with R:

```{r}
lib1_blast_out <- file.path("output/lib_compare",
  paste0("lib_compare_MCHelperAuto_vs_", species, "-", strain, "-lib1.blast.out")
)

lib2_blast_out <- file.path("output/lib_compare",
  paste0("lib_compare_MCHelperAuto_vs_", species, "-", strain, "-lib2.blast.out")
)


blast_comparison <- LoadBlastComparison2(
  lib1_blast_out,
  lib2_blast_out,
  species,
  strain,
  comparison,
)

PlotBlastBarMatches2(blast_comparison)


```

### Extract and examine TEs not shared between libraries
#### Rerun teaid for the missing TEs
- Beware of TEs added due to automatic database matching - the sseqid1 (name in lib1) and the sseqid2 (name in lib2)

```{bash}

bash GonzalezLabServer/tutorials/scripts/rerun_teaid.sh ${auto_mchelper_lib} ${species} ${strain} ${lib1} ${curator1} ${lib2} ${curator2} ${busco_lineage} ${genome_fasta}

```