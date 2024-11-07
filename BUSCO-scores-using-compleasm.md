```
conda create -n compleasm bioconda::compleasm
```

```#!/bin/bash
#SBATCH -J compleasm
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=mstaton1@utk.edu

eval "$(conda shell.bash hook)"
conda activate compleasm
compleasm download fungi
compleasm \
                run \
                -a dd_as111_100x_assembly.hic.p_ctg.fasta \
                -o dd_as111_100x_assembly.hic.p_ctg.compleasm \
                -t 10 \
                -l fungi
```

