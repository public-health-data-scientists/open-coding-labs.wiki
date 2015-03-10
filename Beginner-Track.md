# Getting Started

## [Learn to Use R: Hands-On Guide](http://core0.staticworld.net/assets/2015/02/20/r4beginners_v3.pdf)

**Topics covered:**

* Get your data into R: Importing local and remote files, copying data from your clipboard, saving after import.
* Easy ways to do basic data analysis: Examining a data object, slicing/subsetting your data.
* Painless data visualization: Base R graphics, ggplot2, adding color, exporting graphics.
* Syntax quirks: A few ways in which R is most unlike other programming languages. Plus: How to use SQL syntax within R.
* Additional resources

## [Data Structures in R](https://ramnathv.github.io/pycon2014-r/learn/structures.html)

To make the best of the R language, you'll need a strong understanding of the basic data types and data structures and how to operate on those. It is **very important** to understand because these are the objects you will manipulate on a day-to-day basis in R.

# Interactive R Walkthroughs

## [Swirl](http://swirlstats.com/students.html)

New to R? Don't know where to start? With the help of [Swirl](http://swirlstats.com/), you can learn how to use R straight out of RStudio. Install the Swirl package, load it, and follow the instructions. 

**For a basic overview of R**, install the "R Programming: The basics of programming in R" course by running the code below:

```{r}
install_from_swirl("R Programming")
```
**Topics covered:**

- Workspace and files
- Working with vectors
- Missing values
- Matrices and data frames
- Logic
- ```lapply```, ```sapply```, ```vapply```, ```tapply```
- Simulations
- Dates and Times

## [Codeschool](https://www.codeschool.com/courses/try-r)

For a quick start on R, no installations required. For those of you who want a taste of what it's like coding in R.

**Topics covered:**

- Using R: A gentle introduction to R expressions, variables, and functions.
- Vectors: Grouping values into vectors, then doing arithmetic and graphs with them.
- Matrices: Creating and graphing two-dimensional data sets.
- Summary Statistics: Calculating and plotting some basic statistics: mean, median, and standard deviation.
- Factors: Creating and plotting categorized data.
- Data Frames: Organizing values into data frames, loading frames from files and merging them.
- Real-World Data: Testing for correlation between data sets, linear models, and extending R with additional libraries.

# Best Practices

## [R Style Guide](http://adv-r.had.co.nz/Style.html)

As with any programming language, a consistent style is key to effective collaboration, communication, and organization. In this brief documentation, you will learn suggested coding conventions in R. If you're not a fan of the underscores, check out this [alternative style guide](http://google-styleguide.googlecode.com/svn/trunk/Rguide.xml). In any case, **be consistent!**

## [LCFD (Load, Clean Func, Do)](http://stackoverflow.com/questions/1429907/workflow-for-statistical-analysis-and-report-writing/1434424#1434424)

Organizing data projects can be a pain. Here's a simple model to help streamline tasks that are common to typical data analysis projects.