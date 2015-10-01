**DOWNLOAD**

`git clone https://github.com/oursu/Genetwork`

**INSTALLATION**

**Dependencies**

You need your R to have: `ggplot2`, and `gridExtra`. If your base installation does not have these, you can install them in your own library through `install.packages("ggplot2",lib=<your library>)` and then set your environmental variable `R_LIBS` to point to this. (For instance, I do `install.packages("ggplot2",lib='/srv/scratch/oursu/code/software/R/')`, and then `export R_LIBS=$R_LIBS:/srv/scratch/oursu/code/software/R/`

**Installing the package**

Now, to use the package you will need Rstudio. On nandi, you can access it by typing: 

`ssh -L localhost:8787:localhost:8787 <SUNETID>@nandi.stanford.edu`, and then going to the internet to the URL `localhost:8787`.

Once in Rstudio, click in the bottom right corner on Packages -> install -> Install from: Package archive. Add the path to `Genetwork/Genetwork_0.0.0.9000.tar.gz` and click Install.

**PLAYING THE GAME**

Install the package by typing:
`
