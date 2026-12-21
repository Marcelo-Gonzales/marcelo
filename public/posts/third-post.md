---
title: "FE Blog Series: Buckling of Columns"
---

# FE Blog Series: Buckling of Columns
As I've stated in the previous blog post, I'm currently preparing for the FE Mechanical exam, which I plan to take on March 17 of 2027. I'm not sure how much more marketable it will make me, but I believe it's good knowledge baseline to have for any mechanical engineer. Also, preparing for this exam keeps me busy and engaged during this period of unemployment. I think it's just one of those activities where I get the most bang for my buck. It helps me review the fundamentals, I get a certification that is widely respected in industry, and it helps me prepare for job interviews. 

I have about 12 weeks to finish preparing for this exam, so I decided to make an educational post about a topic that I think is particularly interesting every week till I take the exam. For example, this week I spent time reviewing **Mechanics of Materials**, which is a very important subject for any mechanical engineer interested in machine design. It's also a very broad subject with a myriad of cool subtopics. For this week's FE Blog Series post, I will talk about the last **Mechanics of Materials** subtopic I reviewed: **Buckling of Columns**

## Definitions

Before, I continue with today's post, I must define some important terminology:

**Buckling:** whenever a column is subject to an axial load and deflects laterally

**Columns:** are long members of a structure which are subjected to axial loads which cause compressive stress

**Critical Load:** this is the load that a column can withstand before failing

**Ideal Column:** a column which is perfectly straight and made of a homogeneous material

## Critical Load

As stated earlier, the critical load is the axial load a column is subjected to right before it starts deflecting laterally. Let's call this load $P$. Also, for this derivation, I'm using **Mechanics Of Materials by R.C. Hibbeler** as reference. We start of by using the case of a simple column of length L. This column has a spring of stiffness k attached to the column at $\frac{L}{2}$. This is done in order to get to the derivation quickly instead of getting caught up by discussing how isotropic solid materials have intrinsic elastic moduli and therefore structures made out of these materials have a coefficient of stiffness k.

![Simple Column](https://mechanics.ju.se/SolidMechanics/graphics/Buckling_spring_model.svg)

*Figure 1: Bar And Spring Model (Cenanovic, n.d. [1])*

This force $P$, mentioned in the previous paragraph, will cause a deflection at $\frac{L}{2}$ of $\theta\frac{L}{2}$. $\theta$ is the angle the column makes with the vertical line created by the load $P$. The deflection is also $\theta\frac{L}{2}$ because we are assuming the angle that the column makes against the vertical axis is small. Further, based on previous assumptions, the restoring force of the spring is $F = k\theta\frac{L}{2}$. $P$ also has two horizontal components $P_{x} = P \tan\theta$ and again due to the small angle assumption, the aforementioned equation becomes $P_x{} = P\theta$.

Additionally, noticing that the disturbing force is $2P_{x} = 2P\theta$ and setting it equal to restoring force of $k\theta\frac{L}{2}$ and cancelling $\theta$ out, the following equation is the result:

$$
P_{cr} = \frac{kL}{4}
$$

Which is the case when the system is in equilibrium, so any load less than $\frac{kL}{4}$ will be in equilibrium. Any load $P$ greater than $\frac{kL}{4}$ will cause displacement and instability of the structure. What's interesting about this resulting equation is that it doesn't depend on $\theta$ thus the structure will remain in the deflected state even if it's affected by small disturbances. Another thing to note is that this equation is only sufficient for simple columns and more work is needed in order to derive an equation to capture cases where a column is supported by different types of connectors, such as pin supports.

## Pin Supports
To start of the derivation for the critical load $P$ of a pin supported column, it is assumed the column is an **ideal column**. It is also assumed that the load $P$ will act on the centroid of the column. For the deflection caused by the load $P$, the symbol $v$ will be used. The relation of the internal moment M to the deflection $EI\dfrac{d^2 v}{dx^2} = M$ will be needed for this derivation.

And it's easy to see that that $M = -Pv$, so the moment deflection equation becomes $EI\dfrac{d^2 v}{dx^2} = -Pv$, which is a second order homogeneous differential equation in the form of $\dfrac{d^2 v}{dx^2} + \frac{P}{EI} = 0$. The solution for such equations is in the form of $v = C_1\sin(\sqrt{\frac{P}{EI}}x) + C_2\cos(\sqrt{\frac{P}{EI}}x)$. The cosine portion of this equation can be eliminated using boundary conditions since $v = 0$ at $x = 0$ and $v = 0$ at $x = L$.

![Pinned Columns](https://mechanics.ju.se/SolidMechanics/graphics/Buckling_pinned.svg)

*Figure 2: Pinned column with deflection $w$. **Note: In the derivation $v$ is used instead of $w$** (Cenanovic, n.d. [2]).*

The remaining equation of $C_1\sin(\sqrt{\dfrac{P}{EI}}L) = 0$ can only be true if $\sqrt{\frac{P}{EI}}L = n\pi$ with $n = 1,2,3,...$, which results in $P = \dfrac{n^2\pi^2EI}{L^2}$. The smallest value of $P$ is when $n = 1$, which is the critical load for a pinned column $P_{cr} = \dfrac{\pi^2EI}{L^2}$. This equation is called the *Euler load* to honor the Swiss mathematician who discovered it.

Things to note about the equation derived is that n corresponds to the number of curves created by the load on the column. Also, it is important to observe that the equation depends the material's stiffness (E) as well as the geometry (I and L). Therefore, some design options engineers have when constructing columns are selecting materials with a large modulus of elasticity and/or modifying the cross-sectional area to minimize the moment of inertia (i.e, wide-flange vs square). Another thing to consider is that the buckling will happen on the axis where the moment of inertia is the greatest. These are just a few things to consider when designing columns.

## References

1. Hibbeler, R. C. (2014). *Mechanics of Materials* (2nd ed., pp. 661-668). Pearson.
2. Cenanovic, M. (n.d.). *9.19 Buckling*. Applied Mechanics. [https://mechanics.ju.se/SolidMechanics/Buckling.html](https://mechanics.ju.se/SolidMechanics/Buckling.html)

