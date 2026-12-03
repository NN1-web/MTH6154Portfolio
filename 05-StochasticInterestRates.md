# 5. Stochastic interest rates

[Back to contents](README.md)

## Summary

**Hedging against uncertain i/r**

Forward rate agreement: contract signed between a bank and a counter party

- at time $t_1$ counterparty deposits £P in the bank
- at time $t_2$ bank pays counterparty £P(1+R), Where $R=r(t_2-t_1)$, r is the annualised rate

For the bank to hedge this position, they take a loan of the size $£PD(t_1) to be paid at $t_1$ which they deposit in a bank until t_2. At time $t_1$, the loan is the same as the counterparty pays to the bank. The loan that was deposited, now at $t_2$ is equal to $\frac{£PD(t_1)}{D(t_2)}$. This is the amount paid to the counterparty. 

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

Imagine we are buying a coupon bond, the company signs a paper, with face value £650k in 3 years, with a coupon rate of 5% - being quarterly coupons n=4. 
Calculate the fair price for this Bond.

We need to calculate the NPV of these cashflows:

- Coupon value at each payment, $C=(0.05/4)650k=8.125k$, since the bond has a face value of 3 years and the coupon is paid quarterly, there are $3*4=12$ coupons paid all together
- The last cashflow is £650k paid in t=3

$\therefore$ the NPV of these cashflows are:

$$NPV=\displaystyle\sum_{i=1}^{12}e^{-ri/4}8.125+e^{-r3}650$$

lets take r=2%:

$\therefore$ the fair price $\approx£706.54k$

## Solved exercises

### Exercise 4.1 (from Exercise Sheet 4)

1) Face value = £200k, c=6% - therefore the sum of yearly coupons will be - $0.06*200k=12k$,
since they are paid semi-annually, the coupon paid every six months is equal to $12k/2=6k$

Since it is a 3-year bond, they pay two coupons each year and then in the last year they pay the face value plus the last coupon.

$\therefore$ the cashflows are as followed: (6k, 6k, 6k, 6k, 6k, 206k), each interval being 6M. 

redeemable at par = £200k, if redeemed at its 3 year date.

### Exercise 4.3 (from Exercise Sheet 4)

3) The connection between the discount factor and zero-coupon bonds, is the pricing of these bonds. Let’s say the face value of the bond is £P, the i/r is r, and t is time.

The price of the bond is equal to the NPV of the bond, which is:

$$D(t)P$$, where D(t) is the discount factor, for example for instantaneous rates, $D(t)=e^{-rt}$

## Spreadsheet

[04-Bonds.xlsx](spreadsheets/04-Bonds.xlsx):

This excel file calculates the fair price of a bond.

Inputting: coupon rate in A1, n in B1, face value in C1, t in D1, r in E1.
