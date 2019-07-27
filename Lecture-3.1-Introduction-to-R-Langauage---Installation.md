# Introduction to R language

## 1. R for Data Science books

We will nor review here the history of R language and go ahead, adopting a hands on points of view. The interested reader are referred to the following additional lectures:

* [R Programmming for Data Science](https://leanpub.com/rprogramming). A very good introduction to R programming focused in Data Science.

* [R for Data Science](http://r4ds.had.co.nz/index.html) Grolemund Garret and Hadley Wickham excellent book resource for Data Science.


## 2. R and Rstudio installation

Rstudio is a R script manager tool which is very useful for coding, debooging, instaling and creating packages. It also can be integrated to Git, R marckdown and Shiny, which makes it a very powerful tool. Hence, we will use it during this course.  

* **Linux** A gist on how to install R and Rstudio on linux can be found [here](https://gist.github.com/caramirezal/2c5cbd43fd48fd181260fd2c52275694). 

Install R using the following commands:

```
sudo add-apt-repository 'deb https://ftp.ussg.iu.edu/CRAN/bin/linux/ubuntu xenial/'
  
sudo apt-get update

sudo apt-get install r-base

sudo apt-get install r-base-dev
```

Then, install Rstudio by tiping:

```
sudo apt-get install gdebi-core

wget https://download1.rstudio.org/desktop/xenial/amd64/rstudio-1.2.1335-amd64.deb

sudo gdebi rstudio-1.2.1335-amd64.deb 

rm rstudio-1.2.1335-amd64.deb
```

* **Windows** Easy to install .exe files can be downloaded for windows OS. Links for R and Rstudio can be found [here](http://www.est.colpos.mx/R-mirror/) and [here](https://www.rstudio.com/products/rstudio/download/#download), respectively.

## 3. Essential R

There a two main forms to execute R routines and commands. Type R in a Linux or Windows shell, this will open a log session with a different prompt `>` waiting for R commands. Type your first R command:

```
print('Hola, mundo')
```

You can leave the current R session by typing `q()`. To access help and manual documentation type `?function`, for example `?print`. Use 'q' keyboard in order to exit help screen. Another way for executing R commands can be carried out by using an R script. Create a text file called 'r_script.R' and writte the above-mentioned `print('Hola, mundo')` command as in this [example](https://raw.githubusercontent.com/caramirezal/dataScience/master/scripts/r_script.R). Then, execute the R script by typing:

```
Rscript r_script.R
```

The output will be displayed in the screen and most be equal to the previous method of command execution.






