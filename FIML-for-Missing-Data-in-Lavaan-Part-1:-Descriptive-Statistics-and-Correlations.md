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