This tutorial demonstrates how to use auxiliary variables in a regression model using FIML to deal with missing data. Auxiliary variables are variables that are not part of the substantial model, but are thought to contain information related to missingness in one or more variable in the model. 

<p>This is the third post in a series that demonstrates how to us full information maximum likelihood (FIML) estimation using the R package <code>lavaan</code>. In this post, I demonstrate two methods of using auxiliary variable in a regression model with FIML. I am using data and examples from Craig Ender's website <a href="http://www.appliedmissingdata.com/book-examples.html">Applied Missing Data</a>. The purpose of these posts is to make the examples on Craig's website, which uses Mplus, available to those who prefer to use <code>lavaan</code>.</p>

<p>Mplus allows you to use auxiliary variable when using FIML to include variables that help estimate missing values with variables that are not part of the analytic model. There may be variables that are correlated with variables with missing values or variables that are predictive of missing. However, these auxiliary variable are not part of the model you wish to estimate. See Craig's book <a href="http://www.amazon.com/Applied-Missing-Analysis-Methodology-Sciences/dp/1606236393/ref=sr_1_1?ie=UTF8&amp;qid=1402932586&amp;sr=8-1&amp;keywords=applied%20missing%20data%20analysis">Applied Missing Data Analysis</a> for more information about auxiliary variables.</p>

<p>I recently attended a workshop where Craig showed us how to use the auxiliary command in Mplus to make use of auxiliary variables. However, <code>lavaan</code> does not have this option. He also showed us what he call a 'brute force' method to include auxiliary variables in Mplus. Here is how to do it in <code>lavaan</code>.</p>

<h1>Brute Force Method</h1>

<p>This model is the same as used in my last post, where <strong>job performance</strong> (jobperf) is regressed on <strong>wellbeing</strong> (wbeing) and <strong>job satisfaction</strong> (jobsat). In this example these three variables are the only ones which we want to model. However, <strong>tenure</strong> and <strong>IQ</strong> are related to missingness in these variables. So, we want to use them to help us better estimate our model of interest. If we included them as predictors in the regression model, it would allow us to use all the available information in these five variables, but it would change the model substantially. We can use auxiliary variables to better estimate the original model.</p>

<h2>Import Data</h2>

<p>First we import data, name the variables, and recode the -99's to <code>NA</code>.</p>
```
# employeeAuxiliary.R ---------------------------------------------------

# R packages used
library(lavaan)
```
## Import text file into R as a data frame.
```
employee &amp;lt;- read.table("path/to/file/employee.dat")
```
## Assign names to variables.
```
names(employee) &amp;lt;- c("id", "age", "tenure", "female", "wbeing", "jobsat", 
                 "jobperf", "turnover", "iq")
```
## Replace all missing values (-99) with R missing value character 'NA'.
    employee[employee==-99] &amp;lt;- NA


<h2>Create Regression Model Object (Brute Force)</h2>

<p>Basically, the brute force method entails correlating the auxiliary variables with other auxiliary variable, the predictors, and the residuals for the outcome variable.</p>
```
# The b1* and b2* are labels used in the Wald test below
model &lt;- '
jobperf ~ b1*wbeing + b2*jobsat
wbeing ~~ jobsat
wbeing ~~ turnover + iq
jobsat ~~ turnover + iq
jobperf ~~ turnover + iq
turnover ~~ iq
'
```

<h1>Fit and Summarize the Model</h1>

```
fit &lt;- sem(model, employee, missing='fiml', fixed.x=FALSE, 
           meanstructure=TRUE)
summary(fit, fit.measures=TRUE, rsquare=T, standardize=T)
```

## Wald test

<p>Just as we did in the previous post.</p>
```
lavTestWald(fit, 
            'b1 == 0
             b2 == 0')
```

<h2>Using <strong>auxiliary</strong> Command in <code>semTools</h2>

<p>First, load the <strong>semTools</strong> package</p>
```
library(semTools)
```

<h2>Create Regression Model Object</h2>

<p>Next, create a model object with just the model of interest</p>

<pre><code>model2 &lt;- '
jobperf ~ wbeing + jobsat
'
</code></pre>

<p>Then, create a vector of the names of the auxiliary variables</p>

<pre><code>aux.vars &lt;- c('turnover', 'iq')
</code></pre>

<h2>Fit the Model</h2>

<p>Then, fit the model to the new model object.</p>

<pre><code>fit2 &lt;- sem(model2, employee, missing='fiml', meanstructure=TRUE, fixed.x=FALSE)
</code></pre>

<p>Using this model object,  fit another model that incorporates the auxiliary variables using the <strong>sem.auxiliary</strong> function from the <code>semTools</code> package.</p>

<pre><code>auxfit &lt;- sem.auxiliary(model=fit2, aux=aux.vars, data=employee)
</code></pre>

<p>Finally, summarize the model object that includes the auxiliary variables.</p>

<pre><code>summary(auxfit, fit.measures=TRUE, rsquare=TRUE, standardize=TRUE)
</code></pre>

<p>There you have it! Two way to use auxiliary variables in a regression model using <code>lavaan</code>.</p>
