Ch 9
Ch 10
Ch 11

dplyr review
- fundamental verbs:
	- Select (certain columns of data)
		- dat |> 
		- select(-starts_with("Q_")) -> filtered_dat
	- Filter (specific rows)
		- filter(dat, Grade == 13)
		- filter(dat, Browser == "Chrome" & Age >= 35)
	- Arrange (puts rows/cases in a certain order)
		- dat |> 
		- select(c(1:6,26)) |> 
		- arrange(CARS)
	- Mutate (creates new columns)
		- dat <- dat |> 
		- mutate(CARS_score = rowSums(across(starts_with("Q_"))), 
		- CARS_center = (CARS_score - mean(CARS_score))/sd(CARS_score))

Statistical Review
- Descriptive statistics:
	- measures of central tendency
		- mean, median, mode
		- mean(dat$CARS, trim = .10) will remove the top and bottom 10% of cases
	- measures of variability
		- range: max - min value
		- interquartile range: amount of spread in the middle half of the data
		- variance: var(dat$CARS)
		- standard deviation: sd(dat$CARS)
	- measures of shape
- The main idea of statistics is to make statements about a sample of observations not just describe them:
	- Probability theory:
		- how likely specific events are to occur, and how those odds change over time
	- binomial distribution:
		- used when the data are based upon a number of discrete trials (categorical) which result in 1 of 2 mutually exclusive outcomes (success/failure) (dichotomous)
- Distribution functions:
	- r: generates random numbers based upon the distribution
	- d: calculates the density of the distribution at a particular point
	- p: finds the cumulative probability for a value (chance of 7+ heads when flipping a coin 20 times)
	- q: calculates quantile of a distribution given a numeric vector (25th, 50-th, 75th percentiles fo the number of tails when flipping a coin 20 times)
- Normal distribution describes a continuous phenomenon
	- platykurtic (flat)
	- leptokurtic (pointy, kurtosis >3)
	- mesokurtic (just right, kurtosis ~ 3)
- Standard scores: mean deviations standardized by an average measure of variability
	- number of standard deviations between raw score and mean
- Z-scores: a particular parameterization of standard scores which have a mean of 0 and sd of 1
	- z = X - u / o
	- how many standard deviations a single data point is above or below the mean of a dataset
	- assumes we know μ (mu): The population mean (average). an σ (sigma): The population standard deviation, which we rarely do in populations (sampling error)
- Law of large numbers: the larger the sample, the more representative it is, on average, of the population it was drawn from
- Sampling distribution: distribution of a sample statistic for all possible random samples of a particular size (n) that can be obtained from a population
	- centered at the population parameter they are estimating (μ the population mean)
	- Their width is referred to as the **standard error**: how accurately sample data represents the whole population
		- measures the accuracy with which a sample distribution represents a population
	- Sample standard deviation: how good a guess a sample mean is of the population mean (larger the standard error of the mean the worse the sample mean is)


Lecture Testing Mean Differences
- knowing the parameters of μ = 65 and σ = 10, a = /05 two tailed so Zcrit is +-1.96
- intervention sample: n=30 and sample mean: x = 55.53, s = 10
- is 55.53 significantly different from 65?
	- Calculating z score for the sample mean: Z = (sample mean - population mean) / population standard deviation
	- (55.53 - 65) / 10 - sqr30 = -5.19 -> this is less than -1.96 so its significant and therefore reject null
- custom function for a z test:
- z.test <- function(x, mu, sigma, alpha - .05){
	- z <- (mean(x) - mu)/(sigma/sqrt(length(x)))
	- p <- pnorm(q = z, mean = 0, sd = 1)
	- out <- data.frame(xbar = mean(x),
		- z = z,
		- p.val = p,
		- sig = if(p <= alpha/s | p >= (1-alpha/2)) TRUE else FALSE)
	- return(out)
- }

- Effect size:
	- large sample sizes can produce significant statistics with little practical importance; tells how practically important the difference between sample and population mean is (in standard deviations, 0.8+ is a large effect)
	- 