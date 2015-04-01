# Functions

## [Functions: A Gentle Introduction](http://nicercode.github.io/guides/functions/)

R has many built in functions, and you can access many more by installing new packages. So there’s no-doubt you already *use* functions. This guide will show how to write your own functions, and explain why this is helpful for writing nice R code.

## [Functions: Digging Deeper](http://software-carpentry.org/v5/novice/r/02-func-R.html)

How do functions work exactly? This guide gives you a decent primer about what's going on under the hood so you can learn how to create functions with ease.

## [Functions: Advanced](http://adv-r.had.co.nz/Functions.html)

So you think you know functions? Think again. Take a trip down function lane with Hadley Wickham as he teaches you everything you needed to know about R and more.

# Loops

## [Repeating Things in R](http://nicercode.github.io/guides/repeating-things/)

The nice way of repeating elements of code is to use a loop of some sort. A loop is a coding structure that reruns the same bit of code over and over, but with only small fragments differing between runs. In R there is a whole family of looping functions, each with their own strengths. This resource will get you started.

## [Meet the "apply()" Family](https://nsaunders.wordpress.com/2010/08/20/a-brief-introduction-to-apply-in-r/)

`apply`, `sapply`, `lapply`, `vapply`, `mapply`, `tapply` - why are there so many and when the heck am I supposed to use them? This blog post answers your burning questions.

# Data Manipulations

## [Getting and Cleaning Data](http://swirlstats.com/students.html)

The raw data you collect in the field will rarely be ready to analyze or visualize until you tidy it up! If you don't know what a tidy dataset is, you can read more about it [here](http://vita.had.co.nz/papers/tidy-data.pdf). 

Know what a tidy data set is? Great. Learn how to manipulate and tidy up your data using the ```dplyr``` and ```tidyr``` packages in R! Interactive tutorial courtesy of [Swirl](http://swirlstats.com/). Install the Swirl package, load it, and locate the "Getting and Cleaning Data" course:

```{r}
install_from_swirl("Getting and Cleaning Data")
```
## [dplyr: wrangle data with SQL-like syntax](http://cran.rstudio.com/web/packages/dplyr/vignettes/introduction.html)

The `dplyr` library includes simple methods to implement the split-apply-combine logic of data transformations. Need to get the mean height value stratified by gender? Easy. Need to call a complex user-created function on grouped variables? Done. This guide walks you through the basics of `dplyr` with worked examples. Stop wasting time and start dplyr-ing today!

## [tidyr: reshape data like no tomorrow](http://blog.rstudio.org/2014/07/22/introducing-tidyr/)

Ever needed to reshape data from a "long" to "wide" format? Well, you can finally stop hassling with PROC TRANSPOSE. `tidyr` solves all your problems with two easy-to-use functions: `gather()` and `spread()`.

# Regression Analysis

## [UCLA IDRE: Data Analysis Examples](http://www.ats.ucla.edu/stat/dae/)

What kind of public health people would we be without smashing your head over with some regression? While far from the most exciting to look at resource out there, UCLA IDRE has some solid examples on how to do regression analysis in R. You can even compare the code to STATA and SAS before you wave goodbye to them forever. Good riddance!

# Data Visualization

## R

### [Quick Intro to ggplot2](http://blog.echen.me/2012/01/17/quick-introduction-to-ggplot2/)

Is there anything worse than typing PROC SORT and PROC FREQ over and over again in your SAS code? Yes. Yes there is. And that would be making ANY kind of visualization in SAS: histograms, scatterplots, line graphs, boxplots... the list goes on. Learn to love data visualizations using the ```ggplot2``` package in R. Find out [how it works](https://ramnathv.github.io/pycon2014-r/visualize/ggplot2.html) and explore the [the documentation](http://docs.ggplot2.org/current/) to find the function that meets your visualization needs!

## D3

D3 is a great JavaScript library for building some beautiful, interactive data visualizations. Before diving into D3, one should probably have the following:

	• a basic knowledge of HTML/CSS,
	• a basic knowledge of javascript,
	• a fair understanding of data visualization principles.

This [Quora post](http://www.quora.com/How-do-I-learn-D3-js) fleshes out what “basic” means in this particular context. Good primers to get started with D3:

### [Scott Murray’s D3 Book](http://chimera.labs.oreilly.com/books/1230000000345/index.html)

Lots of code snippets, set-up guides, and worked examples

### [Udacity Course](https://www.udacity.com/course/ud507)

If you like MOOCs, this is probably the best resource right now for learning D3 and Data Visualization.

### [Official D3 Wiki](https://github.com/mbostock/d3/wiki/Tutorials)

Links to tons of tutorials written by D3 users around the world.

### [2000 D3 Examples and Demos](http://techslides.com/over-2000-d3-js-examples-and-demos)

If you’re ready to move past the introductory material, the best way to hone your skills is to find a D3 visualization you’re particularly interested in and work methodically through the source code. Take the time to understand what each function does and how the code ultimately generated the graph. There are tons of D3 examples on this site, so there should be no problem finding a cool viz.

# Coursera Courses

##[Data Scientist's Toolbox](https://www.coursera.org/course/datascitoolbox)
Get an overview of the data, questions, and tools that data analysts and data scientists work with.

##[R Programming](https://www.coursera.org/course/rprog)
Solidify your R knowledge

##[Reproducible Research](https://www.coursera.org/course/repdata)
You're halfway through your data analysis, and you've amassed a bunch of code, text, and graphs. Wouldn't it be neat if there were some way of knitting all of this stuff together? Well, there is! Learn how to create a report using a Markdown doc.
