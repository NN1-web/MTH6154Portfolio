# 6.Equities and derivatives

[Back to contents](README.md)

## Summary

**Lognormal**

Expectation of a lognormal random variable is:

$$E(x)=e^{\mu+\frac{\sigma^2}{2}}$$ 

If $x\sim N(\mu, \sigma^2)$, $e^x\sim lognormal(\mu, \sigma^2)$.

Through the use of this definition, $Var(x) = E(x^2)-E(x)^2$ we discover that the Variance of a lognormal random variable is:

$$Var(x)= e^{2\mu + \sigma^2}(e^{\sigma^2}-1)$$

If $x\sim N(\mu, \sigma^2)$, $e^x\sim lognormal(\mu, \sigma^2)$. 

The unis of the variance is $£^2$, using standard deviation gets rid of this square.

**Rolling investment**

This is where the investment is reinvested in the deposit after a stated amount of time. For example, you could invest £40 in a 1 month rolling deposit, for 1 year, with the 1st month i/r being 2.3% - the later i/r modelled by $N(0.04, 0.005^2)$. This would mean that every month your deposit is reinvested, with the new i/r for that month, up to a year - 12 months. 

To model this three assumptions are made:
1) Each new i/r are normal random variables
2) Each new i/r are independant
3) Each new i/r have same mean and variance

Since we use instantaneous rates, calculations such as deposit value, mean and variance can be calculated using the sum of r independent normal random variables - using the same formulae as in week 5 notes. 

**Variable income**

We will model a price of a stock at time t as $S_t$, for simplicity we model t as discrete - discrete time stochastic processess.

If you want to by a stock in the future, you might be worried about the price going up. You can sign a contract with a bank, which basically fixes the price of the stock to K.

A contract to buy N shares of stock, at time T, with the price of K is called a forward contract. $K=\frac {S_0}{D(T)}$ and is called the fair forward rate. This is a hedged price for the bank. 

In the future, the price of stock S, can either go down or up. So you may end up paying more if the price goes down. The payoff of this forward is therefore:

$$f(S_T)=S_T-K$$, this is the value of the forward contract when it expires. 

**Options**








## My example

Imagine a company deposits £100k into a bank at time t=1/12 (1 month), with the agreement that the company will take out £100k(1+r) at time t=3/12 (3 mmonths).
Determine the annual rate r given to the company by the bank, assuming that the deposit is hedged. Given $D(t_1)=1/1.2$ and $D(t_2)=1/1.1$

We have been given P=100k, t_1=1/12, t_2=3/12, $D(t_1)=1/1.1$, $D(t_2)=1/1.2$

We use the formula above to get: 

$$\frac{£100(1/1. 1)}{(1/1.2)}=£100(1+r(3/12-1/12))$$

with some rearrangement: $$(\frac{(1/1.1)}{(1/1.2)}-1) \frac{12}{2}=r$$

$$\therefore r \approx 0.5455$$


## Solved exercises

### Exercise 5.1 (from Exercise Sheet 5)

1)a) the instantaneous rate = $e^{(rt)}$, since the t= 1 year and r = 0.03% with prob 0.3, in one years time we would have $£Pe^{0.03 * 1}$ with prob 0.3
for the other rate, since the t= 1 year and r = 0.035% with prob 0.7, in one years time we would have $£Pe^{0.035* 1}$ with prob 0.7

The expected value will be the sum of each outcome x each respective probability:

$$0.3(£Pe^{0.03 * 1}) + 0.7(£Pe^{0.035* 1})$$

1)b) spot rate formula is given as (1+R), since the t= 1 year and r = 0.03% with prob 0.3, in one years time we would have $£P(1+0.03)= £1.03P$ with prob 0.3
for the other rate, since the t= 1 year and r = 0.035% with prob 0.7, in one years time we would have $£P(1+0.035)= £1.035P$ with prob 0.7

Again, the expected value will be the sum of each outcome x each respective probability:

$$0.3(1.03P)+0.7(0.035P)= 1.0335$$

### Exercise 5.2 (from Exercise Sheet 5)

1)a) The expected rate, is the sum of each rate x each respective probability:

$$0.3(0.03)=0.7(0.035)=0.0335$$

1)b)  $$e^{0.3(0.03)=0.7(0.035)}=e^0.0335 \approx 1.03407$$

1)c) This is the calculation done in the previous q, 1)a) simply without the value £P:

$$0.3e^{0.03 * 1} + 0.7e^{0.035* 1} \approx 1.03407$$

1)d) In general, this is not the case. In general, $$E(e^q) \neq e^{E(q)}$$. In fact, referring to the notes, Let $Z=e^q$, then the $E(z)=E(e^q) \geq e^{E(q)}$, as $e^q$ is a convex function. 

## Spreadsheet

[05-StochasticInterestRates.xlsx](spreadsheets/05-StochasticInterestRates.xlsx):

This excel file calculates the hedged i/r the bank would offer a customer if they deposited P in a bank from $t_1$ to $t_2$, with differing r in E5. It also calculates what the value of the deposit will be at $t_2$ in D5.

Inputting: $r(t_1)$ in A1, $r(t_2)$ in B1, £P in C1, $t_1$ in D1, $t_2$ in E1.
