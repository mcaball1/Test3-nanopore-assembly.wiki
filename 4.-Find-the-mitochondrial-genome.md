```
mkdir 3_mt
```

```
cd 3_mt
```

```
ln -s ../../../raw_data/dd_100X_oatk.mito.ctg.fasta .
ln -s ../1_hifiasm/dd_as111_100x_assembly.hic.p_ctg.fasta .
```

```
conda activate minimap2
minimap2 -x asm5 dd_as111_100x_assembly.hic.p_ctg.fasta dd_100X_oatk.mito.ctg.fasta >assembly-vs-mito.minimap2.paf
```