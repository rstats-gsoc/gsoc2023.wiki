# Background

In this project, you shall reproduce work related to concepts referenced in
[Expected Returns: _An Investors Guide to Harvesting Market Rewards_](https://www.wiley.com/en-us/Expected+Returns%3A+An+Investor%27s+Guide+to+Harvesting+Market+Rewards-p-9781119990727) by 
[Antti Ilmanen](https://www.aqr.com/About-Us/OurFirm/Antti-Ilmanen).
 
From the Description;

> This comprehensive reference delivers a toolkit for harvesting market rewards 
from a wide range of investments. Written by a world-renowned industry expert, 
the reference discusses how to forecast returns under different parameters. 
Expected returns of major asset classes, investment strategies, and the effects 
of underlying risk factors such as growth, inflation, liquidity, and different 
risk perspectives, are also explained. Judging expected returns requires 
balancing historical returns with both theoretical considerations and current 
market conditions. Expected Returns provides extensive empirical evidence, 
surveys of risk-based and behavioral theories, and practical insights.

# Related work

You will use some functions found in popular `R` in finance packages such as `FactorAnalytics` and 
`PerformanceAnalytics`. While extremely helpful, these packages don't construct factors, variables, or features
which is the aim of this project.


# Details of the `Expected Returns` project

This will be a series of functions to create a factor analysis framework researchers can use to input data, 
and construct any factor they wish.

Mentors will guide your understanding of the topic, support the learning of best 
practices in software development for quantitative finance using `R`, and 
provide high quality market data for testing & validating these approaches.

Students engaged in this project will obtain a deeper understanding of:  
 
- 1. Factor Analysis & active portfolio management  
- 2. This will be a factor analysis framework research can use to input data, and construct any factor they wish.


# Repositories useful for porting functions to R

[Open source cross-sectional asset pricing repository](https://github.com/OpenSourceAP/CrossSection)

[Replication Process in Finance](https://github.com/bkelly-lab/ReplicationCrisis/tree/master/Analysis)

## Approaches to Dynamic asset weighting examples

Hou, Kewei and Mo, Haitao and Xue, Chen and Zhang, Lu (2016). _Which Factors?_


**Value-oriented equity selection**, chapter 12.

Asness, Clifford and Frazzini, Andrea (2012). _The devil in HML's details_

Asness, Clifford S. and Moskowitz, Tobias J. and Pedersen, Lasse Heje (2013). _Value and momentum everywhere_


**Commodity Momentum and trend following**, Chapter 14.

Moskowitz, Tobias J and Ooi, Yao Hua and Pedersen, Lasse Heje (2012). _Time Series Momentum_

Balts, Kosowski (2012). _Demystifying Time-Series Momentum Strategies: Volatility Estimators, Trading Rules and Pairwise Correlations_

Balts, Kosowski (2013). _Momentum Strategies in Futures Marketsand Trend-Following Funds_

Ari Levine, Yao Hua Ooi, Matthew P. Richardson, Caroline Sasseville (2016).
_Commodities for the Long Run_

***...and more!***

### Steps for this project:

* Read the texts referenced above
* Get familiar with the [ExpectedReturns project](https://github.com/JustinMShea/ExpectedReturns/tree/master/vignettes).
* Create factor constructor functions for all papers listed above, ie feature engineering in ML parlance.
* Add Unit tests using the `tinytest` R package, throughout the course of creating and testing your functions.


# Mentors

- EVALUATING MENTOR [Justin M. Shea, Executive Director Finance Honors track & Assistant Prof](https://www.linkedin.com/in/justinmshea/)
author of `neverhpfilter`, `wooldridge`, and `phoenixdown` R packages. Contributor
to `PerformanceAnalytics` and `FactorAnalytics` packages. justin.shea@gmail.com
- [Brian Peterson](https://www.linkedin.com/in/briangpeterson/) has 
developed some of the most popular R packages for quantitative finance, and has been a 
GSOC administrator from 2008-2022.
- [Bryan Rodriguez, Quantitative Analyst - FalconX](https://www.linkedin.com/in/bryan506/)
- [Jasen Mackie, Data Science Team Lead - Questrade Financial Group](https://www.linkedin.com/in/jasenmackie/)
- [Erol Biceroglu, Manager Investment Policy - RBC Global Asset Management](https://www.linkedin.com/in/erolbiceroglu/)
- [Soumya Kalra, Data Product Strategy](https://www.linkedin.com/in/soumyakalra/)


# Student-developer

## Applying and tests

Firstly, please reach out to mentors directly with questions. We would love to chat with you and gauge your interest in the project.

Next, please do one or more of the following tests before contacting the mentors above. We encourage work on Linux Debian-based 
distributions.

0. **Pre-req:** Please show show us a Github link, .R, .Rmd, or similar files which demonstrate an R project you've completed.

1. **Easy:** Begin by downloading and building the `ExpectedReturns` and 
`FactorAnalytics` packages locally. List any build errors or issues you encounter on install, and see if you can work through those and get the package to build.

```{r}
library(remotes)
install_github("JustinMShea/ExpectedReturns")
install_github("braverock/FactorAnalytics")
```

2. **Intermediate:** Check the files in the `vignettes` directory and find one that doesn't build and identify bugs.
Message the authors privately with issues you would open (don't post this in public).

3. **Harder:** Reflect on the steps above. How do you interpret the statistical estimates of the vignettes that are working for you?
In addition, was there any repetitious code in the vignette that may be written as a function for future use? If so please include it as an 
example.




## Solutions of tests

Students, please post a link to your test results here.

- EXAMPLE STUDENT 1 NAME, LINK TO GITHUB PROFILE (DO NOT POST YOUR RESULTS IN PUBLIC, PLEASE EMAIL MENTORS)
- SHAZZ ABDUL SAMED, https://github.com/shazzsamed
- ALEX JOHN CALDARONE, https://github.com/alexcaldarone
- KADIR CAGLAR, https://github.com/kcglr

[Ilmanen, Anti. 2011. “Expected Returns.” John Wiley & Sons Ltd. ISBN: 978-1-119-99072-7](https://www.wiley.com/en-us/Expected+Returns%3A+An+Investor%27s+Guide+to+Harvesting+Market+Rewards-p-9781119990727)