# NozzleCalc: User Manual and Solvers Theory

***

## Summary

- [How to Compute the Nozzle Geometry with NozzleCalc](escreva)
  - [How to NozzleCalc with Adapted Rao Method Solver (Rao)](escreva)
  - [How to NozzleCalc with Method of Characteristics Solver (MOC)]
- [The Theory Behind the Solvers](#the-theory-behind-the-solvers)
  - [Theory - Adapted Rao Method Solver (Rao)](#theory---adapted-rao-method-solver-rao)
  - [Theory - Method of Characteristics Solver (MOC)](#theory---method-of-characteristics-solver-moc)

***

## How to Compute the Nozzle Geometry with NozzleCalc

To generate a rocket nozzle profile, NozzleCalc provides two distinct computational approaches. The user must select the specific solver that best fits their design phase and fidelity requirements: the Adapted Rao Method Solver (Rao) or the Method of Characteristics Solver (MOC).

Below is a brief technical overview of each solver to assist in your selection:

**`1. Adapted Rao Method Solver (Rao)`**
* **Type:** Analytical & Empirical Approximation.
* **Best For:** Preliminary Design and Fast Prototyping.
* **Methodology:** This solver implements G.V.R. Rao’s classic approximation technique. Instead of solving the full flow field, it utilizes a geometric approach to fit a parabolic curve between the throat and the exit. This curve is mathematically defined to optimize the turning angle of the exhaust gases for a fixed nozzle length.
* **Assumptions:** The method assumes steady, isentropic, and axisymmetric flow. It relies on empirically derived optimal entrance and exit angles ($\theta_i$ and $\theta_e$) to maximize thrust efficiency while constraining the nozzle's physical envelope.
* **Result:** A smooth, continuous parabolic wall contour that balances divergence losses against weight and length constraints.

**`2. Method of Characteristics Solver (MOC)`**
* **Type:** Numerical Simulation.
* **Best For:** High-Fidelity Analysis and Gas Dynamic Verification.
* **Methodology:** This solver performs a detailed numerical solution of the hyperbolic partial differential equations governing supersonic flow. It generates a computational grid of "characteristic lines" (Mach lines) propagating from the sonic line at the throat, calculating flow properties (Mach number, pressure, flow angle) at each intersection point.
* **Assumptions:** The flow is modeled as steady, inviscid, irrotational, and adiabatic. Unlike the Rao method, which approximates the wall shape, the MOC constructs the wall geometry point-by-point based strictly on the gas dynamic expansion laws required to cancel expansion waves (Reflexion Principle).
* **Result:** A theoretically "perfect" expansion contour for an inviscid fluid, providing the exact coordinates required for shock-free flow within the nozzle core.

### How to NozzleCalc with Adapted Rao Method Solver (Rao)

### How to NozzleCalc with Method of Characteristics Solver (MOC)

To be Implemented.

***

## The Theory Behind the Solvers

### Theory - Adapted Rao Method Solver (Rao)

**`1. Introduction`**

G.V.R. Rao’s method is a approximation technique used to generate the contour of bell-shaped rocket nozzles, specifically designed to maximize thrust efficiency for a fixed nozzle length. By applying variational calculus to the flow equations, the method defines a parabolic wall geometry that optimizes the turning of expanding exhaust gases, ensuring they exit as parallel to the nozzle centerline as possible. This approach allows engineers to significantly shorten the nozzle and reduce structural weight compared to a 15° (or selected angles in NozzleCalc) conical equivalent, all while minimizing the divergence losses that occur when exhaust gases spread laterally rather than directly backward.

The mathematical derivation relies on the Method of Characteristics (MOC) but is constrained by strict inviscid flow assumptions: the gas dynamics are modeled as steady, axisymmetric, irrotational, and isentropic. This implies the assumption of an ideal gas with no friction, no shock waves within the core flow, and no heat transfer across the nozzle walls. Consequently, while Rao’s method generates the optimal geometric profile for ideal expansion, it produces a theoretical "inviscid core" shape that typically requires subsequent boundary layer corrections to account for real-world viscous drag and thermal interactions.

NozzleCalc implements a mathematical framework adapted from Rao’s method, enabling the generation of detailed nozzle profiles directly during the preliminary engine design phase. By dynamically processing flow relations that strictly adhere to Rao’s isentropic hypotheses, the application bridges the gap between approximation and calculation, translating the method’s traditionally empirical geometric guidelines into a streamlined analytical solution.

**`2. The Calculations`**

**`2.1. The Input Parameters`**

In essence, the methodology simplifies Rao’s approach by first characterizing a reference conical nozzle, which serves as the baseline to establish the necessary boundary conditions for generating the optimized Bell contour. The process begins with the definition of the governing input variables: throat radius ($t_r$), propellant's specific heat ratio ($k$), chamber pressure ($P_c$), exit pressure ($P_e$), the initial divergence angle ($\theta$), and the nozzle length fraction (or equivalent lenght, in NozzleCalc) ($len$). These parameters are typically derived from preliminary engine configuration cycles; ballistic simulation software provides the physical dimensions and chamber conditions ($t_r$, $P_c$), while thermochemical equilibrium codes supply the thermodynamic properties ($k$, $P_e$). 

Geometric constraints ($\theta$, $len$) are subsequently determined via design requirement analysis. Regarding the optimization of the length fraction parameter ($len$), standard design practices generally utilize coefficients of $0.6$, $0.8$, or $0.9$ relative to a 15° conical equivalent. However, empirical verification indicates that a coefficient of 0.8 consistently yields the most appropriate contour convergence for experimental sounding rocket applications. Consequently, a value of $0.8$ is strongly recommended for this parameter. This specific configuration provides an optimal trade-off, ensuring high thrust efficiency while achieving significant mass reduction through a shortened nozzle envelope.

**`2.2. Obtaing new parameters`**

**`2.2.1. Expansion Ratio (ε)`**

The primary objective is to calculate $\epsilon$ to define the nozzle's Exit Radius ($R_e$). In scenarios where the exit geometry is already established, $\epsilon$ can be determined simply by the area ratio $A_e/A_t$.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d442f594-46e7-4bdb-89c2-fe18f77d7d61" width="50%">
  <br>
  <em>Fig. 01 – The observable expansion rate in a conical nozzle.</em>
</p>

However, for the preliminary design phase based on pressure parameters, the expansion ratio is governed by the following isentropic relation:

$$
Eq. 01:ㅤㅤㅤㅤ
\epsilon = \frac{A_e}{A_t} = 
\left(\frac{k+1}{2}\right)^{\frac{1}{k-1}}
\left(\frac{P_e}{P_c}\right)^{\frac{1}{k}}
\sqrt{\frac{k+1}{k-1}
\left[1 - \left(\frac{P_e}{P_c}\right)^{\frac{k-1}{k}}\right]}
$$

> Source: Eq. 3-25 in _Rocket Propulsion Elements_ by **George P. Sutton**. This equation assumes steady, one-dimensional, isentropic flow of an ideal gas (no friction or heat transfer).

**`2.2.2. Exit Radius (R_e)`**

Having calculated the expansion ratio ($\epsilon$) in the previous step, we can now determine the nozzle's Exit Radius ($R_e$). This critical dimension is derived directly from the definition of the area ratio relating the exit cross-section to the throat.Starting with the fundamental area ratio equation:$$\epsilon = \frac{A_e}{A_t}$$Rearranging the terms to solve for the Exit Area ($A_e$):

$$A_e = \epsilon \cdot A_t$$

By substituting the formula for the area of a circle ($A = \pi R^2$) for both the throat and exit sections, we obtain:

$$\pi \cdot R_e^2 = \epsilon \cdot \pi \cdot R_t^2$$

Finally, by isolating $R_e$, we arrive at the defining equation for the exit radius:

$$R_e = \sqrt{\epsilon \cdot R_t^2}$$

### Theory - Method of Characteristics Solver (MOC)

To be implemented.



