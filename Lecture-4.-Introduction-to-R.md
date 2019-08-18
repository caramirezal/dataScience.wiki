# 4. Introduction to R language

## 4.1. What is programming?

Computer machines although seems to be very complex and able to perform an allmost infinite number of tasks, are essentially simple. In fact, it can be proven that any programmable algorithm can be given in terms of very few operations (see [Turing machine](https://en.wikipedia.org/wiki/Turing_machine)).

Actually, all computer algorithms can be defined by using a combination of the following operations. 

* Algebraic operations. Multiplication (*), division (/), summa (+) and substraction (-).

* Logic operations. *AND* (&), *OR* (|) and *not* (!).

* Iteration of the above-mentioned operations.

In practical terms, programming is just to writte down a list of instructions given by the allready mentioned operations. Of course, Computer Science is more complex than, but this complexity has to be with mathematics and engineering and not with the coding skills itself. Programming is the basis for real world applications, but definitely, other skills such as mathematics and domain knowledge are required in order to solve problems.

**NOTE**: Remember the definition of logical operations. 

Let *L1* and *L2* be two logical variables. Then

* *L1 AND L2* is **true** if and only if both *L1* and *L2* are **true**.

* *L1 OR L2* is **true** if at least one of the two variables (*L1*, *L2*) is **true**.

* *NOT L1* is the opposite value of *L1*.

## 4.2. Handling errors

You probably have faced error messages during installation or during the execution of commands. Errors can rise from many sources and error handling is a skill you will only adquire with pratice and patiente. There are two common types of errors in R:

* Warning errors: corresponds to soft errors that do not stop the execution of the routine but warns you about about probable issues you may take into account.

* Fatal errors: completely stops the execution of the program or command. Some examples, are that caused by division by zero or by missing dependencies.

When facing problems you most think that is very possible that many other people have encountered the same issue and some of them were are to find a solution. You may be surprise to know how big is the comunity of enthusiastic developers and informaticians sharing questions and showing solutions in the web. Some famous developer communities are biostar (bioinformatics), stackoverflow (informatics in general). 

The best way to look for a solution is simply googling the error message that you got or part of them and following the instructions of someone who have solved the issue. Maybe, there are even video tutorial pubished in the web teaching how to fix your problem. It is not superfluous to mention that you may consult the documentation for every program or library. Remember, you may learn more from failure than success. Some times errors can give you insights about important steps in your workflow.


## 4.3. Data Science R books

We will nor review here the history of R language and go ahead, adopting a hands on points of view. The interested reader are referred to the following additional lectures:

* [R Programmming for Data Science](https://leanpub.com/rprogramming). A very good introduction to R programming focused in Data Science.

* [R for Data Science](http://r4ds.had.co.nz/index.html) Grolemund Garret and Hadley Wickham excellent book resource for Data Science.

* [Data Science Course notes](http://sux13.github.io/DataScienceSpCourseNotes/). Comprehensive set of notes corresponding to the Coursera *Data Science Specialization* from the Johns Hopkins University.


## 4.4. How to execute R commands

There a two main forms to execute R routines and commands. Type R in a Linux or Windows shell, this will open a log session with a different prompt `>` waiting for R commands. Type your first R command:

```
print('Hola, mundo')
```

You can leave the current R session by typing `q()`. To access help and manual documentation type `?function`, for example `?print`. Use 'q' keyboard in order to exit help screen. Another way for executing R commands can be carried out by using an R script. Create a text file called 'r_script.R' and writte the above-mentioned `print('Hola, mundo')` command as in this [example](https://raw.githubusercontent.com/caramirezal/dataScience/master/scripts/r_script.R). Then, execute the R script by typing:

```
Rscript r_script.R
```

The output will be displayed in the screen and most be equal to the previous method of command execution.

## 4.5. Rstudio

Rstudio is a script manager that has a lot of features to make easier the process of programming, debugging, and deploy. We will see only a few of useful functions:

In the menu section:

*  File -> Open file. As in many other GUI programs this option simply open a program file, in this case an R script or a text file.

* Section -> Set working directory. Set the current directory.

* Tools -> Global options. Sets up code indentation, fonts, pane layout, and integration to other software options.

## 4.6. Classes of variables

There are five types of R variables:

* Numerical
* Integer
* Complex
* Character
* Logical

Characters operations will be introduced latter, the rest variables are used along with the algebraic and logic operations defined above.

More complex 'Objects' can be defined using that classes of variables. Here are some of them:

* *Vectors* - Ordered arrays of variables of the same class. 

* *Lists* - Ordered arrays of variables of different classes.

* Matrices - Ordered arrays having variables of the same class. 

* *Data frames* - Ordered lists of vectors. They have column and row attributes.

Another additional 'objects':

* Factors - Ordered vector of integer with associated tags of strings called levels. Intuitively factors can be seen as variable categories.

* User defined - Atomic variables can be combined in customable manners in order to define new objects.



## 4.7. Getting Started

We will revise how to define these variables. Download or copy and paste [this](https://raw.githubusercontent.com/caramirezal/dataScience/master/courses/intro.R) script in a source panel in Rstudio.

* Move down the script lines, press 'ALT+ENTER' or click the 'Run' button and see the output behavior in the shell terminal shown in one of the Rstudio panels.

* As in bash scripting '#' corresponds to a comment in R.

## 4.8. Programming practice

[Swirl](https://swirlstats.com/) is a R package developed for teaching and learning R programming.

1. Installing R packages: Install and load swirl 

* **Linux** installation [notes](https://gist.github.com/caramirezal/1abb539e0a01c9e4e7ab1ff281c8cfa5).

2. Type `swirl()` inside R terminal. Follow the instructions given by swirl. The following lessons are recommended for getting practice for this lecture.
  
 * 1: Basic Building Blocks     
 * 3: Sequences of Numbers       
 * 4: Vectors                    
 * 6: Subsetting Vectors 

