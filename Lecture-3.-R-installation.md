# 3. R installation

## 3.1. R and Rstudio installation

Rstudio is a R script manager tool which is very useful for coding, debooging, installing and creating packages. It also can be integrated to Git, R marckdown and Shiny, which makes it a very powerful tool. Hence, we will use it during this course.  

## 3.2. **Linux** 

Notes on how to install R and Rstudio on linux can be found [here](https://gist.github.com/caramirezal/2c5cbd43fd48fd181260fd2c52275694). 

Install R using the following commands:

```
sudo add-apt-repository 'deb https://ftp.ussg.iu.edu/CRAN/bin/linux/ubuntu xenial/'
  
sudo apt-get update

sudo apt-get install r-base

sudo apt-get install r-base-dev
```

Then, install Rstudio by typing:

```
sudo apt-get install gdebi-core

wget https://download1.rstudio.org/desktop/xenial/amd64/rstudio-1.2.1335-amd64.deb

sudo gdebi rstudio-1.2.1335-amd64.deb 

rm rstudio-1.2.1335-amd64.deb
```

## 3.3. **Windows** 

Easy to install .exe files can be downloaded for windows OS. Links for R and Rstudio can be found [here](http://www.est.colpos.mx/R-mirror/) and [here](https://www.rstudio.com/products/rstudio/download/#download), respectively.