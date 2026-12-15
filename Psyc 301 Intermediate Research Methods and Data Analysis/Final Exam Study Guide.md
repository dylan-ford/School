Z-test
- single-sample Z-test evaluates wheter an observed sample mean $\bar{X}$ was drawn from a specific population with known parameters: μ (known population mean) σ (standard error of the mean), n = sample size
- $$Z = \frac{\bar{X} - \mu}{\sigma_{\bar{X}}} = \frac{\bar{X} - \mu}{\sigma / \sqrt{n}}$$
- 4 step hypothesis testing workflow
	- Formulate hypothesis:
		- two-tailed - $H_0: \mu = \mu_0$ vs. $H_1: \mu \neq \mu_0$
		- one-tailed: $H_0: \mu \le \mu_0$ vs. $H_1: \mu > \mu_0$
	- Establish decision criteria
		- select significance level (alpha = .05)
		- Zcrit = +-1.96
	- Collect Sample data and compute
		- If an intervention sample of $n = 30$ yields $\bar{X} = 55.53$, then: $$Z_{calc} = \frac{55.53 - 65}{1.825} = -5.19$$
	- Make statistical decision
		- Since $|-5.19| \ge 1.96$, reject $H_0$
		- Use pnorm in r to find exact p-value: pnorm(q = -5.19, mean = 0, sd = 1)
			- 1.05147e-07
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

T-test Family
- t is a family of normal distributions which change depending on sample size, The less information we have the wider tcrit vlues are
- one-sample t-Test
	- compare 1 sample mean to benchmark mu$$t = \frac{\bar{X} - \mu}{s_{\bar{X}}} = \frac{\bar{X} - \mu}{s / \sqrt{n}}$$
	- t.test(dat$CARS, mu = 65)
	- t = -13.453, df - 149, p-value < 2.2e-16
	- sample estimates: mean of x 56.987
- independent samples t-test
	- compares means of 2 separate groups (control experimental) to determine if they originate from the same population$$t = \frac{(\bar{X}_1 - \bar{X}_2) - (\mu_1 - \mu_2)}{s_{(\bar{X}_1 - \bar{X}_2)}}$$
	- Student's t-test assumes equal population variance; when variances differ the Welch Correction modifices t-test statistics and degrees of freedom to prevent Type 1 error rates
	- Welch two-sample t-test:
		- mod <- t.test(y ~ gp, data = t_dat) # var.equal = FALSE by default
- paired/dependent samples t-test
	- compare observations obtained from same participants across time (pre/post test)
	- The analysis then proceeds identically to a one-sample $t$-test on difference scores against a benchmark of $0$:
	- mod <- t.test(rmt_dat$post, rmt_dat$pre, paired = TRUE)

ANOVA (One-Way Analysis of Variance)
- 
