**DOWNLOAD**

`git clone https://github.com/oursu/Genetwork`

**INSTALLATION**

You need your R to have: `ggplot2`, and `gridExtra`. If your base installation does not have these, you can install them in your own library (through `install.packages("ggplot2",lib=<your library>)`) and then set your environmental variable `R_LIBS` to point to this. (For instance, I do `export R_LIBS=$R_LIBS:/srv/scratch/oursu/code/software/R/`



bedpe_to_rectangles_byChromosome('/srv/scratch/oursu/3Dgenome/results/processed_data/HiC/counts/intra/GM12878_combined/5kb/chr21/windowData/wWINDOW/chr21_5kb.RAWobserved.norm_SQRTVC.obsOverExp_SQRTVCexpected.wMINI.gz','chr21',30000000,39000000,0,1000000)
