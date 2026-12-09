# 5. Stochastic interest rates

[Back to contents](README.md)

## Summary

**Hedging against uncertain i/r**

Forward rate agreement: contract signed between a bank and a counter party

- at time $t_1$ counterparty deposits £P in the bank
- at time $t_2$ bank pays counterparty £P(1+R), Where $R=r(t_2-t_1)$, r is the annualised rate

For the bank to hedge this position, they take a loan of the size $£PD(t_1)$ to be paid at $t_1$ which they deposit in a bank until $t_2$. At time $t_1$, the loan is the same as the counterparty pays to the bank. The loan that was deposited, now at $t_2$ is equal to $\frac{£PD(t_1)}{D(t_2)}$. This is the amount paid to the counterparty. 

We can express this in terms of a rate. Let $\frac{£PD(t_1)}{D(t_2)}=£P(1+r(t_2-t_1))$, we can rearrange to get r. This is the annualised interest rate. 

We can then draw the conclusion that the forward rate from $t_1$ to $t_2$ is the same equation as r. This is the hedged rate the bank can give the counterparty.

**Stochastic i/r**

Stochastic i/r is when we model the randomness of i/r, treating r as a random variable.

Using instantaneous rates, we can model the r as a normal random variable, introducing randomness: $r_{t_1,t_{1+ \Delta T}} \sim N( \mu, \sigma^2)$

Then if we placed £P in a deposit at $t_1$, then at $t_{1+ \Delta T}$ the value of the deposit will be $£P(e^{\Delta T (r_{t_1,t_{1+ \Delta T}})})$

**Expectation of deposit value**

The equation of the deposit value $£P(e^{\Delta T (r_{t_1,t_{1+ \Delta T}})})$, is a lognormal random variable where $Y= £P(e^{\Delta T (r_{t_1,t_{1+ \Delta T}})}), Y \sim N( \mu, \sigma^2)$

Let $Z=e^q$, then the $E(z)=E(e^q) \geq e^{E(q)}$.

This is proven by by Jensen's theorem, which states that for an arbitrary function f that is convex, $E(f(x)) \geq f(E(x))$. 
Since $e^q$ is convex, this theorem holds. 

## My example

Imagine a company deposits £100k into a bank at time t=1/12 (1 month), with the agreement that the company will take out £100k(1+r) at time t=3/12 (3 mmonths).
Determine the annual rate r given to the company by the bank, assuming that the deposit is hedged. Given $D(t_1)=1/1.2$ and $D(t_2)=1/1.1$

We have been given P=100k, $t_1=1/12$, $t_2=3/12$, $D(t_1)=1/1.1$, $D(t_2)=1/1.2$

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

Inputting: $r(t_1)$ in A2, $r(t_2)$ in B2, £P in C2, $t_1$ in D2, $t_2$ in E2.
