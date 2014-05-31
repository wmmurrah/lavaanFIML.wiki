I attended a workshop recently on how to handle missing data given by Craig Enders. Craig is a bit of a guru on the subject, and has published a great book explaining how to use missing data techniques entitled [Applied Missing Data Analysis][1]. The book is both thorough and accessible. He also has an accompanying [website][2] that contains code and data for the examples in the book. This code is primarily in Mplus, which which can be used to handle missing data either with full information maximum likelihood (FIML) or multiple imputation, the two cutting-edge techniques recommended by many experts these days.

While I also use Mplus, I prefer to use R as much as possible. If you want to do multiple imputation in R, you have several options. But until recently, if you wanted to use FIML in R to run basic models (e.g. regression, ANOVA) you were not as fortunate. Things are different now, thanks to a wonderful package called `lavaan`. While there are also other structural equation modeling programs in `R` that can do FIML (e.g. `sem` and `OpenMx`) I find `lavaan` the easiest to learn and best when you don't really need to use latent variables, but need some way to deal with missing data.

The purpose of this and future posts will be to take some of the examples related to FIML from Craig's website, and translate them into `lavaan'. I hope this will give those who don't have access to Mplus (which is very expensive!) the ability to work through the examples using free and open source software.

## Descriptive Statistics and Correlations

In this first post I start with the basics: how to get descriptive statistics using FIML. The data and code for this example can be found on the [Book Examples][3] page of the website. I also created a github repository with the data and R files, which can be found [here][4]. Remember to replace the file path in the `R` code below with the file path to the folder in which you unzip the data files.

You will also want to read over the `lavaan` documentation and visit the very helpful `lavaan` [website][5] to take advantage of the tutorials there. With these resources at your disposal, you should be able to use replicate the examples in `lavaan`.

### R code

    #***********************************************************************
    # section 4.14 Summary Statistics --------------------------------------
    # Author: William M. Murrah
    #***********************************************************************
    # R packages used
    library(lavaan)
    
    # Import text file into R as a data frame. You can download a zip file
    # of the data from http://www.appliedmissingdata.com/book-examples.html.
    # Remember to replace the file path in the 'read.table' function with 
    # the path to the text file location on your computer.
    employee <- read.table("data/employee.dat")
    
    # Assign names to variables.
    names(employee) <- c("id", "age", "tenure", "female", "wbeing", 
                         "jobsat", "jobperf", "turnover", "iq")
    
    # Replace all missing values (-99) with R missing value character 'NA'.
    employee[employee==-99] <- NA
    
    # Create descriptive model object
    model <- '
    # means
    age      ~ 1
    tenure   ~ 1
    female   ~ 1
    wbeing   ~ 1
    jobsat   ~ 1
    jobperf  ~ 1
    turnover ~ 1
    iq       ~ 1
    
    # variances
    age      ~~ age
    tenure   ~~ tenure
    female   ~~ female
    wbeing   ~~ wbeing
    jobsat   ~~ jobsat
    jobperf  ~~ jobperf
    turnover ~~ turnover
    iq       ~~ iq
    
    # covariances/correlations
    age      ~~ tenure + female + wbeing + jobsat + jobperf + turnover + iq
    tenure   ~~ female + wbeing + jobsat + jobperf + turnover + iq
    female   ~~ wbeing + jobsat + jobperf + turnover + iq
    wbeing   ~~ jobsat + jobperf + turnover + iq
    jobsat   ~~ jobperf + turnover + iq
    jobperf  ~~ turnover + iq
    turnover ~~ iq
    '
    
    fit <- sem(model, employee, missing='fiml')
    
    summary(fit, fit.measures=TRUE, standardize=TRUE)
    
    
    # Get missing data patterns and covariance coverage similar
    # to that found in Mplus output.
    inspect(fit, 'patterns') 
    inspect(fit, 'coverage')
    

## Next:

## FIML for Missing Data in Lavaan Part 2: Regression Analysis

 [1]: http://www.amazon.com/Applied-Missing-Analysis-Methodology-Sciences/dp/1606236393/ref=sr_1_1?s=books&ie=UTF8&qid=1401312750&sr=1-1&keywords=applied%20missing%20data%20analysis
 [2]: http://www.appliedmissingdata.com/
 [3]: http://www.appliedmissingdata.com/book-examples.html
 [4]: https://github.com/wmmurrah/lavaanFIML
 [5]: http://lavaan.org