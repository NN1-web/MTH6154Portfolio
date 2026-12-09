# 2. Present Value

[Back to contents](README.md)

## Summary

Lets say, that you will take out a deposit you've kept in the bank for 10 years. The value of that deposit is now £P*. The present value of this deposit is how much £P you must deposit in the bank to get £P* in 10 years time.

For example, you take out a deposit of £650, its been in the bank for 5 years and with a continuously compounded rate of 2%.
We can write out the formula, with £P*=£650, r=0.02, t=5.

$£650=e^{0.02(5)}£P$ we rearrange this to get, 

$£P = \frac {650} {e^{0.02(5)}} \approx 588.144$

Because of the different rates and ways of calculating rates, this division of the rate, in the example it was $e^{-0.02(5)}$, is generalised and called the discount factor - $D(t)$.
Officially, the discount factor at time t is the present value if £1 - therefore, the present value of £P at time t is $£P*D(t)$.

**Net Present value**

If we have many cashflows happening at different times, then the net present value is the sum of the cashflows present values.
For example with cashflows $C_{1},C_{2}$ at times $t_{1},t_{2}$ respectively, the net present value is = $C_{1}*D(t_{1}) + C_{2}*D(t_{2})$.

Using this definition and geometric series equations, assuming r is +ve, we can calculate the net present value of many cashflows.  

So far we have assumed that i/r stay the same throughout the cashflows, however what if they do not?

If i/r decreases, then the NPV increases as the return on investment is less, vise versa for if the i/r increases. This uncertainty is classified as market risk. 

**Internal rate of return**

In order to check whether or not our investments were good or not, we use this formula to check the annualised rate of return, $r=\frac{p_{1}-p_{0}}{p_{0}*t}$
If $r\leq$ rate given for you deposit - then it is a bad investment. If $r\geq$ rate given for you deposit - then it is a good investment. 
However, this method of evaluation only works if there is one cashinflow and one cashoutflow.

We use the internal rate of return instead, when there are multiple cashflows.

We combine use the NPV equation, equaling it to zero - thus the IRR is the rate at which NPV=0: 

The internal rate of return (IRR) is r, such that at times $t_{0},...,t_{n}$ cash flows are $C_{0},...,C_{n}$ respectively.

$$C_{0}-\frac{C_{1}}{(1+r)^{t_{1}}}-......-\frac{C_{n}}{(1+r)^{t_{n}}}=0$$

Similarly, we can use this equation with a given r instead, simply change the signs and then if the NPV $\leq0$ then is it bad deal (IRR<r), if NPV $\geq0$ then it is a good deal (IRR>r) - as your return is higher than your original £P.

Theorem: At times $t_{0},...,t_{n}$ if there are cashflows $C_{0},...,C_{n}$ respectively, then there is one unique solution to r when NPV=0, this is called the IRR. 
The proof for this is, a) this function is defined at zero - to prove a solution of r exists at NPV=0 and b) it is a decreasing function - to prove uniqueness.

Multiple cashflows are referred to as balanced, net to zero or flat iff NPV=0 or if PV of +ve cashflows = PV of the -ve casflows.

## My example

Say we deposited £800 in a bank, the annualised i/r given to us is 3%. I would like to take out these cashflows in the future. In year 1, I take out £500. In year 2, I take out $350. 
Calculate if the i/r given to me is a good deal or not, using the IRR method.

Using equation we get:

$$800-\frac{500}{(1+r)}-\frac{350}{(1+r)^2}=0$$

$$Let \frac{1}{1+r}=x$$

$$\therefore 800-500x-350x^2=0$$

$$x\approx0.95781 or x\approx-2.38639$$

$$\frac{1}{(1+r)}=0.95781 or =-2.38639$$

$$\therefore r=0.044048 or r=-1.41904$$, since i/r cannot be -ve we disregard this number

$$thus, as IRR=0.044048>0.03$$, this given i/r is a good deal
                                        
## Solved exercises

### Exercise 2.1 (from Exercise Sheet 2)



1) Use the formula mentioned above, $$1000-\frac{500}{(1+r)^2}-\frac{750}{(1+r)^4}=0$$

let $$x=\frac{1}{(1+r)^2}$$

then $$1000-500x-750x^2=0$$

$$x\approx0.868517 or x\approx-1.53518$$

$$then, \frac{1}{(1+r)^2}=0.868517 or =—1.53518$$

$$\therefore r=0.0730275$$ as sqrt of -ve undefined in this course.

IRR=0.0730275 or 7.303%

### Exercise 2.2 (from Exercise sheet 2)

2) using the NPV formula in the notes above,

For A, $$NPV_{A}= £65000D(1)+£75000D(2)+£115000D(3)$$

For B, $$NPV_{B}= £15000+£79000D(1)+£79000D(2)+£79000D(3)$$

2)i) for an annually compounded i/r, D(t)= $\frac{1}{(1+0.0375)^t}$, now replace this formula with the D(t) in both company A and B. 

The formula written out for Company A - $$NPV_{A}= £65000\frac{1}{(1+0.0375)}+£75000\frac{1}{(1+0.0375)^2}+£115000\frac{1}{(1+0.0375)^3}$$

$$\therefore NPV_{A}\approx£235302.31$$

2)i)Company B) $$NPV_{B}\approx£235276.57$$

Thus, Company A offers the better deal with an annually compounded i/r, since $NPV_{A}>NPV_{B}$

2)ii) for continuously compounded i/r, D(t)= $e^{-0.0375*t}$, do as previously.

Company A) $NPV_{A}= £234952.09$
Company B) $NPV_{B}= £234978.28$

Thus, Company B offers a better deal with a continuously compounded i/r, as $NPV_{A}<NPV_{B}$ 

## Spreadsheet

[02-PresentValue.xlsx](spreadsheets/02-PresentValue.xlsx): This calculates the NPV for three cashflows over three years, with four differently compounded i/r.
You change B2, C2, D2 and E2 - with the consecutive cashflows. You change G2, for your chosen i/r. The column B5-8, give the corresponding NPV values. 
