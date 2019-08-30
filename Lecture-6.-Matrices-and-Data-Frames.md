## 6. Matrices and Data Frames

Here, we will see how import data tables into R objects. Tables are rectangular arrays of rows and columns. 

There are two main arrays of tabular data in R:

* **Matrices**: Arrays of values of the same class. 

* **Data Frames**: A list of arrays of the same or different class.

When defining or loading tabular data into R, the recommendation is to use Data Frames for the most cases and using matrices only in the cases where you have good reasons to do it so, for example if you need to perform linear algebra or related algorithms.

If you have tables with mixed classes of data as for example numerical values from experiments labeled with categories, for example, cases or controls, then your only option are Data Frames. In following chapters, you will see that Data Frames are especially good for categorical variables. 

## 6.1. Tabular data formats

Tabular are generally stored in simple text files with different formats that differs in the type of variable separators.

* **TSV**: Tab separated variables file. 

* **CSV**: Comma separated variables file.

In general, it can be defined any tabular array with arbitrary elections of the separator. 

## 6.2. Reading tables into R

The process of reading tables for different formats is kind of an art that requires inspecting the file after loading, proof and error and searching sources of arising issues. Sometimes, errors can arise from an additional separator in a given line or differences in keyboard coding laguages. The process of issues solving is known as debugging. Some advices are:

* Allways inspect the file format, previously. You can use `less` bash command. 

* Test the reading process with little slices first. Read the first 10 lines and scale latter.

* Be aware of data dimensions. Roughly a Data Frame with dimensions: 1.5 M x 120 will size 1.34 GB. 

## 6.3. Data repositories

Repositories are generally web based platforms to store and share data and they can be private or public. One of the main reason to store data in repositories is to increase reproducibility in research. We will make a distinction of both **reproducibility** and **replicability** of experiments. Reproducibility refers to the process of running the same implemented algorithms over some data as in previously reported articles and getting the same results. Whilst replicability means implementing based in the reported pipeline and again observing coincidence between both results [Plesser H E et al, 2017].

These are some examples of repositories for biomedical data:

* [NCBI](https://www.ncbi.nlm.nih.gov/). If you work in a scientific field you surely have used PubMed repository for scientific papers. NCBI has become a repository of repositories from different scientific domains.

* [1000genomes](https://www.internationalgenome.org/). Currently coordinated by the EMBL, was part of an iniciative to perform genotyping for 1000 humans from many countries and share the data in order to create a genetic map for human populations.

## 6.4. Getting Started

Open CONACYT official web page in your browser. 

* Then follow the path: Transparencia -> Consejo Nacional de Ciencia y Tecnología (Conacyt)

* Click on some category associated icon and perform a data query. For example, download 'Sueldos' in the period of 2019.

You can download the above-mentioned file in this [link](https://github.com/caramirezal/dataScience/raw/master/data/8%20LGT_Art_70_Fr_VIII_1er%20semestre_229363.tsv). This file corresponds to a .tsv file that contains "8 LGT_Art_70_Fr_VIII_1er semestre_229363.tsv" file that contains information about CONACYT salaries.

We will revise the following points:

* [Data Frames manipulation](https://caramirezal.github.io/dataScienceCourse/dataframes_matrices-df_manipulation.html). Watch the [video](https://youtu.be/buaJP9_kvi8).

* [Casting values](https://caramirezal.github.io//dataScienceCourse/dataframes_matrices-df_casting_values.html). Watch the [video](https://youtu.be/bzomGHtFHLI).

* [Reading data into R](https://caramirezal.github.io//dataScienceCourse/Lecture_6_df_matrices_reading_data_into_R.html). Watch the [video](https://youtu.be/WmPC2HeaQ48).

* [Looping functions - apply, sapply and lapply](https://caramirezal.github.io//dataScienceCourse/Lecture_6.5_df_n_matrices_apply_functions.html). Watch the [video](https://www.youtube.com/watch?v=UGecRWvpoA8&t=10s).


## 6.5. Programming practice

Go ahead to the following swirl modules:

 * 7: Matrices and Data Frames

 * 10: lapply and sapply

 * 5: Missing Values
