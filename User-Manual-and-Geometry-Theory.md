# NozzleCalc: User Manual and Geometry Theory

**Application of an Adapted Rao Nozzle Design Method for Experimental Sounding Rocket Motors/Engines**

## Kosmos Rocketry - Propulsion Sector

### **Author:** [José Roberto dos Santos Carmo](https://www.linkedin.com/in/joserobertocarmo/)
---
# NozzleCalc's User Manual
`in development`

# NozzleCalc's Geometry Theory

## 1. Introduction

De Laval nozzles, or Bell nozzles, are exhaust nozzles designed to accelerate gases to supersonic speeds, maximizing thrust and enhancing engine performance. With an optimized, non-linear geometry, the Bell nozzle offers superior efficiency compared to conventional conical nozzles, although its conception, modeling, and manufacturing are more complex. These complexities are justified by significant performance gains, especially in high thermodynamic efficiency regimes and gas expansion optimization.

The Bell nozzle is designed to ensure that the exhaust gas flow is directed more parallel to the motor case, minimizing losses associated with off-axis expansion and maximizing useful thrust. This parallel flow alignment is crucial to avoid lateral dispersion of gases, which would reduce efficiency and potentially cause thrust instability.

The Bell nozzle geometry, with its smooth contour and controlled curve, allows for a more precise direction of gases as they accelerate and expand, maintaining the flow nearly perfectly parallel along the exit edge.

Applying Bell nozzle theory imposes challenges due to the precision required in sizing calculations and adjusting variable parameters. The calculation process involves extensive analysis of flow and thermodynamic conditions. Thus, developing an automated computational method (**NozzleCalc**) not only simplifies this task but also provides a standardized approach for obtaining an optimized, high-performance design.

---

## 2. Nomenclature

The following symbols and definitions are used throughout this document and the software:

* **$\epsilon$**: Expansion Ratio Coefficient ($A_e / A_t$)
* **$R_t$**: Nozzle Throat Radius
* **$R_e$**: Nozzle Exit Radius
* **$A_t$**: Nozzle Throat Area
* **$A_e$**: Nozzle Exit Area
* **$k$**: Specific Heat Ratio of the propellant ($C_p/C_v$)
* **$P_c$**: Average Combustion Chamber Pressure
* **$P_e$**: Required Exit Pressure
* **$\theta$**: Angle of the divergent section line of the base conical nozzle
* **$\phi$**: Convergence angle of the Bell nozzle
* **$len$**: Percentage length of the Bell nozzle relative to the base conical nozzle
* **$L_{bell}$**: Length of the Bell Nozzle
* **$\theta_e$**: Initial angle of the spline parameters (Exit Angle)
* **$\theta_n$**: Final angle of the spline parameters (Inflection Angle)

---

## 3. The Method

### 3.1 Initial Parameters
Simplified, the Rao method consists of calculating a conical nozzle to establish calculation parameters and subsequently generating a Bell-type nozzle.

The initial available information includes $R_t$, $k$, $P_c$, $P_e$, $\theta$, and $len$. These parameters can be obtained from initial motor configuration iterations via ballistic simulation software (for $R_t$, $P_c$), propellant properties ($k$), and project requirements ($P_e$, $\theta$, $len$).

**Note on Length % ($len$):** Ideally, the parameter $len$ assumes values of 60%, 80%, or 90%. Empirical verification has shown that using **80% (0.8)** tends to yield results that converge to a more appropriate curve for experimental sounding rocket motors. Therefore, **0.8 is strongly recommended**, providing excellent nozzle performance with considerable mass reduction due to shorter length.

### 3.2 Analytical Parameters
Once initial parameters are defined, we determine new parameters for the design. Starting with the throat radius ($R_t$), the next step is defining the exit radius ($R_e$).

First, the Expansion Ratio ($\epsilon$) is calculated. This coefficient describes the ratio between the exit area and the throat area.

The expansion ratio is calculated by the pressure ratio equation:

$$
\epsilon = \left(\frac{k+1}{2}\right)^{\frac{1}{k-1}} \cdot \left(\frac{P_e}{P_c}\right)^{\frac{1}{k}} \cdot \sqrt{\frac{k+1}{k-1} \left[1 - \left(\frac{P_e}{P_c}\right)^{\frac{k-1}{k}}\right]} \quad (1)
$$

> *Note:* While Rao's original theory often presents expansion ratio relative to Mach number ($M$), obtaining valid Mach numbers in sector tests proved difficult due to temperature estimation challenges. Therefore, the pressure ratio approach (Equation 1) was adopted.

With the conical nozzle expansion ratio calculated, we can find the Bell nozzle length ($L_{bell}$) using a percentage ($len$) of the conical nozzle length:

$$
L_{bell} = \frac{len \cdot (\sqrt{\epsilon}-1) \cdot R_t}{\tan(\theta)} \quad (4)
$$

To find the exit radius ($R_e$), we use the area relation $\epsilon = A_e / A_t$ and circle area formula $\pi \cdot R_e^2 = \epsilon \cdot \pi \cdot R_t^2$, isolating $R_e$:

$$
R_e = \sqrt{\epsilon \cdot R_t^2} \quad (8)
$$

---

## 3.3 Bell Geometry Parameters

### 3.3.1 NozzleCalc Motivation
The focus shifts to defining the spline parameters, modeled by a quadratic Bézier curve, which functions as a curve with a control point in CAD tools. Rao developed his methodology empirically, generating a table (Fig. 3 in original texts) with parabola angles as a function of expansion ratio.

Finding an analytical method to define these values from a 1950s table is challenging. Thus, **NozzleCalc uses interpolation approximations** to determine values based on the obtained analytical parameters.

### 3.3.2 Spline Definition by Control Point
The spline is defined by 3 main points: **N, Q, and E**.
It is a smooth curve connecting two main points (N and E), shaped by an intermediate control point Q. The curve starts at N and ends at E, with its trajectory influenced by Q, creating a smooth continuous shape.

### 3.3.3 General Profile Definition
Before calculating the profile itself, general construction details must be defined.

1.  **Point T:** Defined at coordinates $(0, R_t)$. This is the geometric throat.
2.  **Throat Section:**
    * **Convergence Radius:** Origin center is $1.5 R_t$ above point T. Rotated clockwise with arc length $R_t \cdot \phi$.
    * **Divergence Radius:** Origin center is $0.382 R_t$ above point T. Rotated counter-clockwise until reaching arc length $R_t \cdot \theta_n$. The end of this divergence radius coincides with **Point N**.
    * *(Note: NozzleCalc v3.17+ allows adjusting the 0.382 factor via the "Rounding Factor" input).*
3.  **Parabola Section:** A spline with control point Q and extremities N and E.
    * Line 1 starts from N inclined at $\theta_n$.
    * Line 2 starts from E inclined at $\theta_e$.
    * Both lines intersect exactly at **Point Q**.

---

## 3.4 Parametric Calculations

### 3.4.1 Angles $\theta_n$ and $\theta_e$
These values are obtained via interpolation from Rao's table data. NozzleCalc transforms this table into a matrix to apply Python interpolation methods (bilinear interpolation for lengths other than standard), obtaining intermediate values for $\theta_n$ and $\theta_e$.

### 3.4.2 Coordinates of Points N, E, and Q

**Point N ($N_x, N_y$):**
Found using the divergence circle arc with origin $0.382 R_t$ above T and length defined by $\theta_n$.

$$
N_x = 0.382 \cdot R_t \cdot \sin(\theta_n) \quad (Adapted)
$$
$$
N_y = (0.382 \cdot R_t) + R_t - (0.382 \cdot R_t \cdot \cos(\theta_n)) \quad (Adapted)
$$

*(Note: The trigonometric derivation depends on the reference axis orientation, NozzleCalc handles this internally).*

**Point E ($E_x, E_y$):**
Defined by the nozzle length and exit radius.
$$
E_x = L_{bell}
$$
$$
E_y = R_e
$$

**Point Q ($Q_x, Q_y$):**
Described as the intersection of lines $\vec{NQ}$ and $\vec{QE}$.

$$
\vec{NQ} = m_1 \cdot N_x + C_1
$$
$$
\vec{QE} = m_2 \cdot N_x + C_2
$$

Where slopes are:
$$
m_1 = \tan(\theta_n)
$$
$$
m_2 = \tan(\theta_e)
$$

And intercepts are calculated based on point coordinates.

Finally, **Q coordinates** are solved analytically:

$$
Q_x = \frac{C_2 - C_1}{m_1 - m_2}
$$
$$
Q_y = \frac{m_1 \cdot C_2 - m_2 \cdot C_1}{m_1 - m_2}
$$

These calculations are performed by NozzleCalc's computation engine. Once all points are defined, the user can export these coordinates or replicate the control polygon in CAD software.

---

## 4. Conclusion

This document presents the fundamental theory for the method currently used by **Kosmos Rocketry's propulsion sector** to generate Bell nozzle profiles. While not exactly Rao's original graphical method, it incorporates adaptations and combines theoretical knowledge from various sources, resulting in a practical, applicable computational approach.

---

## 5. References

1.  "The Thrust Optimised Parabolic nozzle", Rick Newlands, April 2017.
2.  "Liquid Rocket Engine Nozzles", NASA SP-8120, July 1976.
3.  "Exhaust Nozzle Contour for Optimum Thrust," G.V.R. Rao, Jet Propulsion 28, 377.
4.  NAKKA, Richard. "Theory of Nozzles". Available at: [nakka-rocketry.net](http://www.nakka-rocketry.net/th_nozz.html).
5.  SREENATH, K. R.; MUBARAK, A. K. "Design and analysis of contour bell nozzle and comparison with dual bell nozzle". Govt. Engineering College Thrissur, Kerala.