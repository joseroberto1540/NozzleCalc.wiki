# NozzleCalc: User Manual and Solvers Theory

***

## Summary

- [How to Compute the Nozzle Geometry with NozzleCalc](#how-to-compute-the-nozzle-geometry-with-nozzlecalc)
  - [How to NozzleCalc with Adapted Rao Method Solver (Rao)](#how-to-nozzlecalc-with-adapted-rao-method-solver-rao)
  - [How to NozzleCalc with Method of Characteristics Solver (MOC)](#how-to-nozzlecalc-with-method-of-characteristics-solver-moc)
- [The Theory Behind the Solvers](#the-theory-behind-the-solvers)
  - [Theory - Adapted Rao Method Solver (Rao)](#theory---adapted-rao-method-solver-rao)
  - [Theory - Method of Characteristics Solver (MOC)](#theory---method-of-characteristics-solver-moc)
- [Post-Computation Analyses](#post-computation-analyses)
  - [Sensitivity Analysis](#sensitivity-analysis)
  - [Flow Separation Analysis (Schmucker Criterion)](#flow-separation-analysis-schmucker-criterion)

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
<p align="center">
  <img src="https://github.com/user-attachments/assets/0b305da1-5268-4b93-a860-103db88ac6dc" width="100%">
  <br>
</p>

1. **Throat Radius:** This value is obtained from the conceptual design phase and must be defined by the user. It corresponds to the critical dimension of the nozzle and must strictly match the value considered during the ballistic analysis performed in software such as OpenMotor or BurnSim. 

2. **Specific Heat Ratio ($C_p/C_v$):** The corresponding value is automatically populated when the user selects a propellant from the preset list. However, if the user encounters discrepancies or has obtained a different value experimentally, they may select "Propellant Preset: Other" to manually input a custom $k$ value.

3. **Chamber Pressure:** This parameter must be input based on the results obtained through the user's prior ballistic analyses and simulations to accurately reflect the stagnation pressure within the combustion chamber.

4. **Exhaust Pressure:** This is selected and defined by the user to set the target pressure for gas exhaustion. Users must be attentive to the fact that while lower pressures increase the expansion ratio, they significantly increase the nozzle length; therefore, mass and machinability analyses should be conducted to decide on the optimal exhaustion point. Through empirical testing, good results have been observed using a value of 1.5 atm.

5. **Divergent Angle:** Representing the divergence angle of the reference conical nozzle, users are advised to maintain values close to 15º, which is the standard upon which the theory is modeled. Small variations in this angle may result in better geometries, so testing iterations is advisable.

6. **Convergent Angle:** This is the convergence angle of the reference conical nozzle, where users are advised to maintain values close to 45º, a well-consolidated standard value. As with the divergent angle, small variations here can result in improved geometries, and iterative testing is recommended.

7. **Equivalent Length:** This defines the nozzle length relative to the reference conical nozzle and is set according to user preference. It is noted that significantly reducing this value tends to yield inconsistent results, so it is extremely advisable to use values close to 0.8 or higher. In empirical tests, a factor of 0.8 has resulted in excellent performance with considerable mass reduction and improved machinability. The software includes a Sensitivity Analysis tab to evaluate how other length values might optimize efficiency, though a CFD simulation is recommended for a reliable efficiency analysis.

8. **Throat Rounding Factor:** This is a rounding factor used to alter the arc immediately downstream of the nozzle throat. It is observed that values close to 2.0 are recommended, as low values or those approaching 1.0 tend to generate abrupt geometric changes for the fluid, which can result in flow displacement.

Now, simply hit the compute button, and your geometry will be generated immediately!

<p align="center">
  <img src="https://github.com/user-attachments/assets/a41460fe-a80d-4e76-b39f-32cefab78091" width="100%">
  <br>
</p>

Below the graph, you will observe three preliminary status indicators regarding your geometry:

* **Calculation Convergence:** This indicates whether your geometry has followed the expected standards. If this fails, it is recommended to verify the inputs related to the Divergent Angle and Equivalent Length. Attention: a failure here does not correspond to a software calculation error, but rather a mathematical deviation from the solver theory used; therefore, it is advisable to review and adjust your inputs.

* **Flow Separation Analysis:** If this indicator fails, it is recommended to increase the Throat Rounding Factor (TRF). Further explanations will be provided [here](#flow-separation-analysis-schmucker-criterion).

* **Efficiency:** This provides a preliminary analytical estimate of the obtained nozzle efficiency.

Note that each of these three returns is calculated independently. Thus, a geometry is considered good (in a preliminary sense) when it achieves a green (positive) visual return on all three factors.

<p align="center">
  <img src="https://github.com/user-attachments/assets/bc203305-e938-482a-b267-960590da60aa" width="75%">
  <br>
</p>

After computing the geometry, it is advisable to conduct post-computation analyses, specifically focusing on Sensitivity Analysis and Flow Separation. A detailed explanation of how to perform these specific analyses within the software environment will be provided [here](#post-computation-analyses).

Upon completion of these checks, your geometry is ready to be transferred to a CAD environment. This can be achieved through three primary methods: export via DXF (which is the most recommended option), export via CSV, or by manually drawing the profile using the calculated coordinates and angles.

To export your curve, navigate through the top menu by selecting File, then Export Geometry, and finally choosing either the DXF or CSV format.

**`How do I draw the manually generated geometry?`**

> Note: This is the most laborious and difficult method, if you export the geometry in DXF, everything will be done automatically.

<p align="center">
  <img src="https://github.com/user-attachments/assets/97eac6c9-b892-4a5e-892c-50c799db5e84" width="50%">
  <br>
</p>

* **Initial Setup:** To generate your geometry manually, the step-by-step process is straightforward. Begin by fixing two construction lines on the X and Y axes of your CAD software. For convenience and to ensure correspondence with NozzleCalc, the geometric center of the throat must be defined as the origin (0,0).

* **Vertical Definition:** Next, you will draw three specific points that will be superimposed on the Y-axis line, meaning their corresponding X-coordinates will be 0. Working from bottom to top, these points define the critical radial dimensions. The first point (Point 1), which is closest to the X-axis, represents the throat wall; its distance from the origin corresponds exactly to the Throat Radius ($T_r$).

* **Arc Centers:** The subsequent points establish the geometry's curvature centers relative to the throat wall. The second point (Point 2) serves as the central point for the divergent section's arc; its vertical distance from Point 1 is calculated as $T_r \times 0.382 \times TRF$. Finally, the third point (Point 3) acts as the central point for the convergent section's arc; its vertical distance from Point 1 is defined as $T_r \times 1.5$.

<p align="center">
  <img src="https://github.com/user-attachments/assets/df95ee72-9b17-4330-b4aa-b1ea25a95abd" width="50%">
  <br>
</p>

Create a _Center Point Arc_ joining Point 3 to Point 1. Define the geometry by applying the 'convergent angle' from NozzleCalc, oriented to the left of the Y-axis.

<p align="center">
  <img src="https://github.com/user-attachments/assets/5943244a-7635-4ff7-978f-db19acb25b51" width="50%">
  <br>
</p>

Repeat the procedure by creating an arc connecting Point 2 to Point 1. Apply the angle $\theta_n$, orienting the curve to the right of the Y-axis.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c0b0d187-5369-483b-b9a2-b1aa036d4d65" width="50%">
  <br>
</p>

Designate the endpoint of this last arc as Point 'N'. Next, create Point 'E' to represent the nozzle exit radius. Position Point 'E' at the $(X, Y)$ coordinates indicated in the NozzleCalc interface.
> Note: You can obtain these coordinates by hovering the cursor over the point on the 2D profile or by consulting the 'Technical Data' tab.

<p align="center">
  <img src="https://github.com/user-attachments/assets/09f12868-89bb-4638-9785-ca309a55076f" width="50%">
  <br>
</p>

From Point N, draw a construction line extending to the right, with an inclination of $\theta_n$ relative to the horizontal.

Similarly, from Point E, draw a line extending to the left, with an inclination of $-\theta_e$ relative to the horizontal.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4b2dc83e-7b07-44b4-9f70-602be441d036" width="50%">
  <br>
</p>

The intersection of these construction lines creates a unique meeting point. This intersection defines the Control Point Q, which governs the curvature of the spline.

<p align="center">
  <img src="https://github.com/user-attachments/assets/2793a628-96c2-49c6-a768-6f4de5f5c5bc" width="50%">
  <br>
</p>

To finalize, select the 'Control Point Spline' tool. The standard procedure for most CAD software is sequential: click first on Point N (start), then on Point Q (curvature control), and finish by clicking on Point E (end).

_Voilà_! You have successfully drawn a parameterized Bell Nozzle profile. The internal geometry is complete; you just need to draw the body of the rest of your nozzle and rotate the profile around the x-axis.

> Note: This is the manual construction method. NozzleCalc automates this entire process, allowing for direct DXF geometry export. This workflow is recommended only if you wish to parameterize your CAD drawing natively using the initial dimensions or to understand the geometry behind the construction method.

### How to NozzleCalc with Method of Characteristics Solver (MOC)

To be implemented.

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

Having calculated the expansion ratio ($\epsilon$) in the previous step, we can now determine the nozzle's Exit Radius ($R_e$). This critical dimension is derived directly from the definition of the area ratio relating the exit cross-section to the throat. Starting with the fundamental area ratio equation:

$$
Eq. 02:ㅤㅤㅤㅤ
\epsilon = \frac{A_e}{A_t}
$$

Rearranging the terms to solve for the Exit Area ($A_e$):

$$
Eq. 03:ㅤㅤㅤㅤ
A_e = \epsilon \cdot A_t
$$

By substituting the formula for the area of a circle ($A = \pi R^2$) for both the throat and exit sections, we obtain:

$$
Eq. 04:ㅤㅤㅤㅤ
\pi \cdot R_e^2 = \epsilon \cdot \pi \cdot R_t^2
$$

Finally, by isolating $R_e$, we arrive at the defining equation for the exit radius:

$$
Eq. 05:ㅤㅤㅤㅤ
R_e = \sqrt{\epsilon \cdot R_t^2}
$$

**`2.2.3. Bell Nozzle Lenght (L_Bell)`**

With the expansion ratio ($\epsilon$) established for the baseline conical profile, we can now compute the optimized length of the parabolic bell nozzle ($L_{bell}$). 

This calculation maintains the same expansion ratio ($\epsilon$) derived in the previous step but applies the length fraction coefficient ($len$) to reduce the nozzle's physical envelope. By scaling the theoretical length of the equivalent conical nozzle by this percentage factor, the final bell length is determined using the following geometric relationship:

$$
Eq. 06:ㅤㅤㅤㅤ
L_{bell} = 
\frac{len \cdot (\sqrt{\epsilon} - 1) \cdot R_t}{\tan(\theta)}
$$

> Geometric derivation based on the length of an equivalent conical nozzle, calculated as $\Delta_{Radius} / \tan(\theta)$ and scaled by the fractional factor len. The term $(\sqrt{\epsilon} - 1) \cdot R_t$ represents the radial expansion ($R_{exit} - R_{throat}$) derived from the area ratio $\epsilon$.

**`2.3. Obtaining the parabolic contour`**

**`2.3.1. The Context`**

With the fundamental Bell nozzle boundary conditions established ($R_t$, $R_e$, $L_{Bell}$), the design process shifts to defining the specific geometry of the wall contour. In modern CAD applications, this contour is typically represented as a continuous spline governed by a control point—specifically, a *Quadratic Bézier Curve*. The primary engineering challenge, and the driving motivation behind NozzleCalc’s development, lies in the precise algorithmic definition of these control parameters.

<p align="center">
  <img width="284" height="266" alt="image" src="https://github.com/user-attachments/assets/12f94fd8-3ba3-4c34-b1b4-599bd7cf4fd0" />
  <br>
</p>

Historically, G.V.R. Rao developed his methodology empirically. By experimentally testing various nozzle geometries and analyzing flow structures, he derived a set of look-up tables correlating the optimal parabolic entrance angle ($\theta_n$) and exit angle ($\theta_e$) with specific expansion ratios. Translating these static, tabular datasets from the 1950s into a continuous analytical function represents a significant hurdle for software development. To resolve this, the NozzleCalc algorithm employs high-order interpolation techniques to dynamically determine these geometric coefficients based on the analytical parameters calculated in previous steps.

The Bell nozzle contour is geometrically defined by three critical coordinates:

- **Point N (Inflection Point):** The starting point of the parabola, located at the nozzle throat inflection.
- **Point E (Exit Point):** The end point of the parabola, located at the nozzle exit plane.
- **Point Q (Control Point):** The intermediate control point governing the curvature of the contour.

<p align="center">
  <img width="238" height="195" alt="image" src="https://github.com/user-attachments/assets/f6cf522e-2e44-430e-adf5-c5a510cbd8e9" />
  <br>
</p>

Mathematically, a quadratic Bézier curve connects the start point ($N$) to the end point ($E$) via a smooth trajectory. The curvature and tangent properties of the spline are governed by the control point ($Q$), which exerts a “gravitational” pull on the curve. This ensures that the contour maintains the correct tangency at both the entrance and exit without passing directly through $Q$ itself, resulting in a smooth, continuous gas dynamics surface.

It is important to note that in Rao’s era, nozzle contours were not defined using CAD-friendly Bézier control points. Instead, the optimal geometry was originally derived through a *Method of Characteristics (MOC)* kernel construction, as illustrated in the diagram below. This graphical technique involves plotting a mesh of intersecting *characteristic lines* (representing Mach waves) propagating from the sonic line at the throat.

<p align="center">
  <img width="321" height="201" alt="image" src="https://github.com/user-attachments/assets/4910458e-fd56-4dba-bf47-a5656d61d701" />
  <br>
</p>

The wall contour (labeled **“Nozzle A Wall Contour”**) is determined iteratively by tracing the boundary required to cancel these expansion waves, thereby forming a *kernel* of flow. Rao’s parabolic method can thus be interpreted as a simplified geometric approximation of this complex characteristic net, developed to ease manufacturing constraints while retaining the majority of the thrust optimization benefits.


**`2.3.2. Geometric Definitions and Coordinate System Setup`**

Before proceeding with the profile calculation algorithms, it is strictly necessary to define the coordinate system and the geometric constraints of the critical sections. The fundamental reference parameter for the entire design is the **Throat Radius** ($R_t$).

<p align="center">
  <img width="500" height="298" alt="image" src="https://github.com/user-attachments/assets/119de3f5-fba3-4626-916e-e882311b31dc" />
  <br>
</p>

In the NozzleCalc coordinate system, the throat is aligned with the vertical axis. The geometric throat, denoted as **Point T**, is defined at the coordinates:

$$
T = (0, R_t)
$$

**`2.3.3. The Throat Region`**

The throat geometry is critical, as it must enable the transition from subsonic to supersonic flow without inducing boundary layer separation or shock formation. To achieve this, the throat region is constructed using two circular arcs that are tangent at **Point T**.

- **Convergence Section (Upstream):**  
  To ensure smooth flow acceleration into the throat, the upstream contour is defined by a radius of curvature of $1.5 \cdot R_t$. The center of this arc lies on the vertical axis at a distance of $1.5 \cdot R_t$ above Point T. The arc is generated through a clockwise rotation governed by the entrance angle $\phi$.

- **Divergence Section (Downstream):**  
  Immediately downstream of the throat, the initial expansion is defined by a tighter radius of curvature of $0.382 \cdot R_t$, commonly referred to as the standard Rao divergence radius. The center of this arc is positioned $0.382 \cdot R_t$ above Point T. This arc is generated via a counter-clockwise rotation until it reaches the inflection angle $\theta_n$. The termination of this arc defines **Point N**, the inflection point of the nozzle contour.

**`2.3.4. The Parabolic Section (Spline)`**

The bell nozzle contour is modeled as a **Quadratic Bézier Spline** defined by three key geometric coordinates:

- **Point N:** Start point of the spline (inflection point).
- **Point E:** End point of the spline (exit plane).
- **Point Q:** Control point governing the curvature of the spline.

Geometrically, the location of the control point **Q** is determined by the intersection of the tangent vectors projected from the spline’s extremities:

- **Line 1:** Originates at Point N and projects forward at the initial parabola angle $\theta_n$.
- **Line 2:** Originates at Point E and projects backward at the exit angle $\theta_e$.

These two lines intersect precisely at **Point Q**, ensuring that the Bézier spline maintains exact tangency and geometric continuity with the throat region at Point N and with the exit plane at Point E. This construction guarantees a smooth, aerodynamically continuous bell contour.

<p align="center">
  <img width="517" height="251" alt="image" src="https://github.com/user-attachments/assets/874470b5-4743-4dfe-84e9-372a24bba1ad" />
  <br>
</p>

**`2.3.5. Parametric Determination of Wall Angles (θ_N, θ_e)`**

To initiate the geometric contour definition, the algorithm must first determine the initial parabola angle ($\theta_n$) and the exit angle ($\theta_e$). Historically, these parameters are derived directly from G.V.R. Rao’s empirical datasets. Since deriving an exact, continuous analytical function for these curves is mathematically impractical, NozzleCalc employs a numerical interpolation strategy to resolve these values.

The graph below presents a visual reconstruction of Rao’s tabular data, illustrating the non-linear relationship between the wall angles and the nozzle expansion ratio ($\epsilon$) across various nozzle length percentages. For expansion ratios exceeding $\epsilon = 50$, the corresponding angular values are obtained through controlled extrapolation.

<p align="center">
  <img width="438" height="310" alt="image" src="https://github.com/user-attachments/assets/7d771c62-945f-4d24-aef7-c7e4568cc747" />
  <br>
</p>

**`2.3.6. Implementation in NozzleCalc`**

To digitize Rao’s methodology, the standard angular tables were converted into a **7 × 8 discretized matrix** within the NozzleCalc codebase. This structural transformation enables the use of Python-based interpolation algorithms to accurately compute intermediate values of $\theta_n$ and $\theta_e$ for any specified expansion ratio ($\epsilon$).

The retrieval and processing of these wall angles are managed through the coordinated execution of five backend functions:

- `findwallangles`
- `interpolate`
- `findnearest`
- `tanThetas`
- `trigTethaR`

> **Note:**  
> The internal logic and detailed mathematical derivations of these helper functions are treated as a *black-box solver* and are therefore outside the scope of this documentation.

With $\theta_n$ and $\theta_e$ successfully computed, the system acquires the necessary directional vectors to determine the **Control Point (Q)** via the linear intersection method described in **Section 2.3.5**, assuming the coordinates of **Points N and E** have already been established.

**`2.3.7. Analytical Determination of Coordinates (N, E, Q)`**

With the initial geometric constraints established, the next phase involves the analytical determination of the coordinates for the three critical control points that define the parabolic spline: the **Inflection Point (N)**, the **Exit Point (E)**, and the **Control Point (Q)**.

**`2.3.7.1. Coordinates of Point N (Inflection)`**

The inflection point **N** marks the transition between the circular throat divergence and the parabolic expansion bell. Geometrically, this point is located at the termination of the divergence arc.

While the standard Rao method typically employs a fixed divergence radius of $0.382 \cdot R_t$, NozzleCalc introduces a parametric variable known as the **Throat Rounding Factor (TRF)**. This scalar parameter allows the engineer to modify the throat geometry to accommodate specific heat flux constraints or manufacturing limitations.

Accordingly, the effective divergence radius ($R_{TRF}$) is defined as:

$$
Eq. 07:ㅤㅤㅤㅤ
R_{TRF} = TRF \cdot 0.382 \cdot R_t
$$

By positioning the center of this curvature on the vertical axis at a distance $R_{TRF}$ above the throat plane (**Point T**), the coordinates of Point **N** are derived trigonometrically from the initial parabola angle $\theta_n$:

$$
Eq. 08:ㅤㅤㅤㅤ
N_x = R_{TRF} \cdot \sin(\theta_n)
$$

$$
Eq. 09:ㅤㅤㅤㅤ
N_y = R_t + R_{TRF} \cdot \left(1 - \cos(\theta_n)\right)
$$

**`2.3.7.2. Coordinates of Point E (Exit)`**

The determination of the exit point **E** is straightforward. With the coordinate system origin aligned with the throat plane ($x = 0$), the longitudinal position of **E** corresponds directly to the total bell length ($L_{bell}$), while its vertical position corresponds to the nozzle exit radius ($R_e$), as calculated in previous steps:

$$
Eq. 10:ㅤㅤㅤㅤ
E_x = L_{bell}
$$

$$
Eq. 11:ㅤㅤㅤㅤ
E_y = R_e
$$

**`2.3.7.3. Coordinates of Point Q (Control Point)`**

The control point **Q** is analytically defined as the precise intersection of two tangent vectors:

- The forward projection vector $\vec{NQ}$ originating from the inflection point **N**
- The backward projection vector $\vec{QE}$ originating from the exit point **E**

These vectors are represented by the following linear equations:

$$
Eq. 12:ㅤㅤㅤㅤ
\vec{NQ} \Rightarrow y = m_1 \cdot x + C_1
$$

$$
Eq. 13:ㅤㅤㅤㅤ
\vec{QE} \Rightarrow y = m_2 \cdot x + C_2
$$

where the slopes ($m$) and intercepts ($C$) are derived from the wall angles:

$$
Eq. 14:ㅤㅤㅤㅤ
m_1 = \tan(\theta_n), \qquad m_2 = \tan(\theta_e)
$$

$$
Eq. 15:ㅤㅤㅤㅤ
C_1 = N_y - m_1 \cdot N_x
$$

$$
Eq. 16:ㅤㅤㅤㅤ
C_2 = E_y - m_2 \cdot E_x
$$

Solving this linear system yields the analytical coordinates of the control point **Q**:

$$
Eq. 17:ㅤㅤㅤㅤ
Q_x = \frac{C_2 - C_1}{m_1 - m_2}
$$

$$
Eq. 18:ㅤㅤㅤㅤ
Q_y = \frac{m_1 \cdot C_2 - m_2 \cdot C_1}{m_1 - m_2}
$$

These analytical procedures are encapsulated within the NozzleCalc backend function `calculaPontos`. Once the coordinates of points **N**, **E**, and **Q** are resolved, the nozzle geometry becomes fully constrained and ready for spline generation.

### Theory - Method of Characteristics Solver (MOC)

To be implemented.

---

## Post-Computation Analyses

### Sensitivity Analysis

<p align="center">
  <img src="https://github.com/user-attachments/assets/e0d173d0-e40d-47c8-80d8-e665175b83c4" width="75%">
  <br>
</p>

> Note: This feature is intended for preliminary design sizing. Since it relies on ideal gas approximations, it may not perfectly reflect real-world physical behavior (e.g., flow separation). For definitive efficiency data, validation via CFD simulation is required. Nevertheless, for standard and well-defined geometries, this analysis offers a high-fidelity approximation.

**`1. Overview`**

The **Sensitivity Analysis** tab is a powerful optimization tool designed to help you balance nozzle physical dimensions against performance. In rocketry, a longer nozzle typically yields higher efficiency by directing the exhaust flow more axially. However, beyond a certain point, the added weight and drag of a longer bell outweigh the marginal gains in thrust.

This module visualizes exactly where your design stands on this trade-off curve, allowing you to choose a length that maximizes performance without unnecessary mass.

**`2. How to Use This Feature`**

**`2.1. Define Base Geometry`**
Ensure you have already input your combustion chamber and throat parameters in the main design tab. NozzleCalc uses these as the baseline for the analysis.

**`2.2. Analyze the Graph`**

**`2.2.1. X-Axis (Length Percentage):`**
  Represents the nozzle length relative to a standard 15° conical nozzle (or a 100% theoretical Rao bell). A value of 80% means the nozzle is 80% the length of the theoretical maximum, which is a standard industry target for bell nozzles.

**`2.2.2. Y-Axis (Total Efficiency):`**
  Represents the estimated efficiency of the nozzle in converting potential energy into kinetic energy (thrust).

**`2.3. Locate Your Design`**

- Look for the **Red Dot ("Current Design")**. This indicates your currently selected configuration.
  - **L:** Represents your current Length Percentage.
  - **Eff:** Represents the calculated Efficiency for that length.

**`3. Optimize`**

Observe the **Green Curve (Efficiency Curve)**. You will notice that the curve rises steeply at first and then flattens out (diminishing returns).

**Recommendation:**
- If your red dot is on the steep part of the slope, increasing length will yield significant thrust gains.
- If your dot is on the flat plateau (right side), you can likely shorten the nozzle (reducing weight) with negligible loss in thrust.

**`4. Technical Note: How It Is Calculated`**

**`4.1. The Calculation Method`**

The sensitivity analysis is performed by iterating the nozzle geometry through various truncation percentages of a standard Rao Bell Nozzle (Parabolic Approximation).

- **Reference Definition:**  
  The software first calculates the length of an equivalent 15° (or your selected divergence angle) conical nozzle with the same expansion ratio. This serves as the 100% length reference (\( L_{100} \)).

- **Iterative Solving:**  
  NozzleCalc generates virtual profiles at different fractions of this length (e.g., \( 60\%, 70\%, \dots, 100\% \)).

- **Efficiency Factors:**  
  For each length fraction, the software calculates the Divergence Efficiency (\( \eta_{div} \)).

  As the nozzle gets shorter (for a fixed expansion ratio), the wall angles near the exit become steeper. This increases the non-axial flow component (divergence loss), reducing the thrust coefficient (\( C_f \)).

  Conversely, a longer nozzle straightens the flow (improving \( \eta_{div} \)) but introduces more surface area, which can slightly increase boundary layer friction (though in this specific chart, the primary driver is usually geometric divergence).

**`4.2. Result`**

The plotted **Total Efficiency** is primarily a function of the Momentum Efficiency, derived from the average exit angle relative to the rocket's axis.

$$
\text{Eq. 19:}\qquad
\eta_{total} \approx \frac{1 + \cos(\theta_{exit})}{2}
$$


> **Note:** The industry standard for an optimal trade-off is typically found between **80% and 85% length**, where the nozzle achieves roughly the same efficiency as a 15° (or your selected divergence angle) cone but with significantly less length and weight.

---

### Flow Separation Analysis (Schmucker Criterion)

<p align="center">
  <img src="https://github.com/user-attachments/assets/9bae6b8c-1f96-4fc8-8a2a-81062352292c" width="75%">
  <br>
</p>

> **Disclaimer:**  
> This module performs a **Quasi-1D analytical estimation**. While Schmucker's criterion is the industry standard for preliminary sizing, it assumes ideal gas behavior and simplified geometry. Final verification via **3D CFD (Computational Fluid Dynamics)** is strongly recommended to account for complex viscous effects and thermal boundary layers.

**`1. Overview`**

The **Flow Separation** tab serves as a critical stability check for your nozzle design. It predicts if and where the supersonic exhaust gas will detach from the nozzle walls due to over-expansion.

Flow separation creates a chaotic environment inside the nozzle, potentially causing dangerous side-loads, mechanical vibrations, and structural failure. This tool visualizes the pressure battle between the expanding gas and the external atmosphere.


**`2. How to Use This Feature`**

**`2.1. Define Ambient Condition`**  
In the input field, enter the expected atmospheric pressure for the flight altitude (e.g., 101325 Pa for Sea Level). The software automatically converts units if you select atm, psi, or MPa.

**`2.2. Run Analysis`**  
Click **"🔄 Update Plot"**.

**`2.3. Read the Graph`**

- **Blue Line (Wall Pressure):**  
  The static pressure of the gas pushing against the nozzle wall.

- **Red Dashed Line (Separation Limit):**  
  The critical pressure threshold calculated via the Schmucker Criterion.

- **Gray Dotted Line:**  
  The ambient pressure.

**`2.4. Interpret the Result`**

- **Stable Flow:**  
  The Blue line stays above the Red line for the entire nozzle length.

- **Separation Detected:**  
  The Blue line crosses under the Red line. An **"X"** marker will appear at the exact coordinate where separation begins.

**`3. Technical Note: Calculation Methodology`**

The analysis is performed numerically along the discretized length of the nozzle. It is not a single-point calculation, but a continuous evaluation of the flow regime.

**`3.1. Discretization & Isentropic Expansion`**

The software generates a high-resolution array of points representing the nozzle axis (\( x \)). For each point \( x_i \), the solver calculates the local area ratio \( A/A^* \), solves for the local Mach number (\( M_i \)), and derives the Wall Pressure (\( P_{wall} \)) using isentropic flow relations.

**`3.2. Numerical Schmucker Limit`**

Parallel to the pressure calculation, the software computes the Schmucker Stability Limit for every single point along the nozzle. Instead of a constant value, this limit changes dynamically based on the local Mach number.

For each index \( i \) along the nozzle length:

$$
\text{Eq. 20:}\qquad
P_{limit}[i] = P_{ambient} \times \left( 1.88 \cdot M[i] - 1 \right)^{-0.64}
$$

This generates a *critical pressure curve* (the red dashed line) specific to your nozzle's geometry and the chosen altitude.

**`3.3. Intersection Search (Discontinuity Analysis)`**

To find the separation point, the algorithm performs a numerical intersection search. It iterates through the pressure arrays scanning for the condition where the internal energy of the flow is no longer sufficient to maintain wall attachment:

$$
\text{Eq. 21:}\qquad
P_{wall}[i] \le P_{limit}[i]
$$

**Logic:**
- The code scans from the throat (\( x = 0 \)) towards the exit.
- **The Crossing Point:** The first index \( i \) where this condition is met is flagged as the **Separation Point**.
- **Physical Meaning:** This geometric location represents the formation of a shock wave or boundary layer detachment. The portion of the nozzle after this point essentially becomes *dead weight*, producing drag instead of thrust.

> **Disclaimer:**  
> This module performs a **Quasi-1D analytical estimation**. While Schmucker's criterion is the industry standard for preliminary sizing, it assumes ideal gas behavior and simplified geometry. Final verification via **3D CFD (Computational Fluid Dynamics)** is strongly recommended to account for complex viscous effects and thermal boundary layers.




