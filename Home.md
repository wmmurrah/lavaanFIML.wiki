# FIML for Missing Data in Lavaan
The purpose of this repository is to take some of the examples related to full information maximum likelihood (FIML) estimation on the Applied Missing Data [website][1], and translate them into `lavaan’. The code on the website in mostly for Mplus, which is quite expensive. I hope this will give those who don’t have access to Mplus the ability to work through the examples using free and open source software.

The website is based on the book entitled [Applied Missing Data Analysis][1] by Craig Enders.  The book is both thorough and accessible. He also has an accompanying [website][2] that contains code and data for the examples in the book. This code is primarily in Mplus, which which can be used to handle missing data either with full information maximum likelihood (FIML) or multiple imputation, the two cutting-edge techniques recommended by many experts these days.

While I also use Mplus, I prefer to use R as much as possible. If you want to do multiple imputation in R, you have several options. But until recently, if you wanted to use FIML in R to run basic models (e.g. regression, ANOVA) you were not as fortunate. Things are different now, thanks to a wonderful package called `lavaan`. While there are also other structural equation modeling programs in `R` that can do FIML (e.g. `sem` and `OpenMx`) I find `lavaan` the easiest to learn and best when you don't really need to use latent variables, but need some way to deal with missing data.

The purpose of this and future posts will be to take some of the examples related to FIML from Craig's website, and translate them into `lavaan'. I hope this will give those who don't have access to Mplus (which is very expensive!) the ability to work through the examples using free and open source software.
## License

This code is free and open source software, licensed under GPL.
[1]: http://www.appliedmissingdata.com/
[2]: http://www.amazon.com/Applied-Missing-Analysis-Methodology-Sciences/dp/1606236393/ref=sr_1_1?s=books&ie=UTF8&qid=1401312750&sr=1-1&keywords=applied%20missing%20data%20analysis