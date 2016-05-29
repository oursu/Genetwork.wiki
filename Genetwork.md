Contact: oursu@stanford.edu

**SUMMARY**

**Genetwork** is an R package that shows you genome 3D data, and allows you to manually annotate these data. What a dream come true! The program will show you successive images of 3D data across the genome, and you will manualy click on genomic coordinates (for instance delimiting interactions, loops, domains). This manual annotation will be stored as a bedpe file that you can later use and analyze.

![](https://github.com/oursu/Genetwork/blob/master/img.png)

**DOWNLOAD**

`git clone https://github.com/oursu/Genetwork`

**INSTALLATION**

**Dependencies**

You need your R to have: `ggplot2`, and `gridExtra`. If your base installation does not have these, you can install them in your own library through `install.packages("ggplot2",lib=<your library>)` and then set your environmental variable `R_LIBS` to point to this. (For instance, I do `install.packages("ggplot2",lib='/srv/scratch/oursu/code/software/R/')`, and then `export R_LIBS=$R_LIBS:/srv/scratch/oursu/code/software/R/`

**Installing the package**

Now, to use the package you will need Rstudio. See below for how to run Rstudio depengin on your cluster.

*Nandi*

On nandi, you can access it by typing: 

`ssh -L localhost:8787:localhost:8787 <SUNETID>@nandi.stanford.edu`, and then going to the internet to the URL `localhost:8787`.

Once in Rstudio, click in the bottom right corner on Packages -> install -> Install from: Package archive. Add the path to `Genetwork/Genetwork_0.0.0.9000.tar.gz` and click Install.

*Corn*

On corn, you can do the following:
`ssh -X <SUNETID>@corn.stanford.edu`, which will allow you to login and have X forwarding, which Rstudio needs.
Then, load Rstudio: 

`module load R/3.1.2`

`module load rstudio/0.98.953`

Run Rstudio as:
`rstudio` which will open up an Rstudio session.

Once in Rstudio, click in the bottom right corner on Packages -> install -> Install from: Package archive. Add the path to `Genetwork/Genetwork_0.0.0.9000.tar.gz` and click Install.

**QUICK START**

I have already created files for you to annotate. The first example is GM12878, chr21.

All you have to do to start annotating is type:

`require(Genetwork)`    
`chromosome="chr21"`   
`bedpefile=paste('/srv/scratch/oursu/3Dgenome/results/Genetwork_analysis/HiC/counts/intra/5kb/',chromosome,'/wWINDOW/',chromosome,'_5kb.RAWobserved.norm_SQRTVC.obsOverExp_SQRTVCexpected.wWINDOW.wMINI.gz',sep='')`              
`start=0`       
`end=40000000`      
`wsize=10000000`     
`outdir=<output directory>`       
`outpref="Loops"` (whatever you want to annotate - this serves only for your personal understanding)     
`dev.off()`     
`plot.new()`          
`bedpe_to_rectangles_byChromosome(bedpefile,chromosome,start,end,wsize,outdir,outpref)` 

You will be shown a picture of an interaction matrix, with red meaning high interaction frequency and blue meaning low interaction frequency (see image above). 

Every time you see a new picture you need to:

1) Click on the bottom left corner (marked by lines), then click on the top right corner. This tells the program how to convert from pixels to genomic coordinates. 

2) Annotate interactions, domains, etc. The program assumes that for every interaction (which you can think of as a rectangle in the matrix), you will first click the bottom left corner and then the top right corner.

3) Once you are done with an image, click on the top right of the plot on the button entitled "Finish", to move on to the next image.

Once you are done, you should see bedpe files created with the annotations you have just made, in the output directory you have specified.    
`