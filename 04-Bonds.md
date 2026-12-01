<img width="81" height="25" alt="image" src="https://github.com/user-attachments/assets/3de2bfce-c4a8-47a9-8294-3a8f9c5ed3da" /># 4. Bonds

[Back to contents](README.md)

## Summary

**Bonds**

Bonds are similar to loans, however they are standardised, not just between two parties, therefore they can be brought and sold in a market. 

If you are a bond holder, the bond issuer states they will give back a larger sum at the end - face value, or give smaller regular fixed amounts as well - coupons. 

If i/r increases - value of the bond decreases, if i/r decreases - value of the bond increases. 

*Two types of bonds*

- Corporate bonds: Company bonds, considered more credit risky
- Sovereign Bonds: Government bonds, considered generally less risky

Zero-coupon bond: no coupon bond - priced by $£PD(t)$, where P is the bond value at t=T, and $D(t)=e^{-rt}$. The proof includes showing that otherwise there would be arbitrage, proof by no-arbitrage. 

Coupon bonds: bonds with coupons - priced by the NPV of all cashflows, including both coupons and face value, using instantaneous rates with the discount factor.

The IRR in bonds is called the bond yield. 

Spot rates are defined by: $$\frac{1}{(1+S_T)^T}=D(T)$$

**Forward rate**
The bank can promise a deposit rate of $fT_1,T_2$ (forward rate) for a deposit made at $T_1$ until $T_2$, with no risk .

$$fT_1,T_2=\frac{(1+S_{T_1})^{1/2}}{(1+S_{T_2})^{1/4}}-1$$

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

[03-Immunisation.xlsx](spreadsheets/03-Immunisation.xlsx):

This excel file calculates for both +ve and -ve cashflows: NPV, duration and convexity - shown by the last three yellow tables. 

Inputting: r in cell B2, Liabilities in column D and the liabilities t in column E, Assets in column H and the assets t in column I. All the blue tables.
