
```
cd /lustre/isaac/proj/UTK0318/test3/analysis
```

```
mkdir mcaball1
```

```
cd mcaball1/
```

```
mkdir Flye
```

```
ln -s /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq .
```

```
conda create -n flye bioconda::flye
```

```
#!/bin/bash
#SBATCH -J flye
#SBATCH --nodes=1
#SBATCH --cpus-per-task=16
#SBATCH -A ISAAC-UTK0318
#SBATCH -p campus
#SBATCH -q campus
#SBATCH -t 24:00:00
#SBATCH --mem=80G
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=mcaball1@utk.edu

eval "$(conda shell.bash hook)"
conda activate flye

nanopore_reads=/lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq
output_dir=/lustre/isaac/proj/UTK0318/test3/analysis/mcaball1/Flye

echo "Nanopore Reads: $nanopore_reads"
echo "Output Directory: $output_dir"

flye --nano-raw $nanopore_reads \
     --out-dir $output_dir \
     --threads 16 \
     >& flye_assembly.log


```

```
conda create -n gfatools bioconda::gfatools
conda activate gfatools
for GFA in *.p_ctg.gfa; do
        OUT=$(echo $GFA | sed 's/.gfa/.fasta/')
        gfatools gfa2fa $GFA > $OUT
done
```

