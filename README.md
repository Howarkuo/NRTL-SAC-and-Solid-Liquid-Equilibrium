# CHEMENG 141 x NRTL-SAC and Multiokle Solid–Liquid Equilibrium

## Building Thermodynamic Model
1. **Define Target, system , Boundary** : phase equilibria (like vapor-liquid or liquid-liquid splits), enthalpy/entropy changes, reaction equilibria, or pure-component properties? Decide whether you are analyzing a closed system or a control volume, and identify key mass, heat, and work interactions. Note temperature, pressure, and composition ranges, **is it  near critical points or high pressures?**
2. **Classify Species and Phases**:  Group components as gases, non-polar hydrocarbons, polar/associating liquids (like water or alcohols), electrolytes, or polymers. Anticipate phase behavior: Check if multiple liquid phases, gas solubilities, or solids might form
3.  Pick a Model Family: Equations of state (e.g., **Peng-Robinson, SR**K): Good starting point for light gases, hydrocarbons, high pressures, and near-critical conditions.**Activity coefficient models (e.g., NRTL, UNIQUAC, UNIFAC)**: Common for non-ideal polar liquids at low to moderate pressures, especially when liquid-liquid equilibrium matters.Specialized models: Look at electrolyte packages** (like eNRTL) for ions, PC-SAFT or SAFT** for polymers/associating fluids, or dedicated steam/reference tables when applicable
4.  Check Parameters and Simplify: Verify interaction data: Check if binary interaction parameters exist for critical pairs—especially key splits in distillation or flash calculations. Use predictive options (like UNIFAC) if parameters are missing.
Make clean assumptions: Start simple (such as **steady state, ideal behavior, or negligible heat loss**) and add complexity only when needed
5. Run sanity checks: Compare outputs against experimental data, steam/reference tables, or physical intuition (like phase splits, signs of heat/work, and limiting behavior).
Iterate: Refine parameters, swap models, or tighten assumptions if predictions fall short.


NRTL-SAC (Nonrandom Two-Liquid Segment Activity Coefficient) is a model for calculating activity coefficients in nonideal liquid mixtures. This notebook uses it to predict the saturation mole fraction of a crystalline nonelectrolyte in pure solvents and in blends of two solvents.

## Papers 
- Chen, C.-C., & Crafts, P. A. (2006). Correlation and prediction of drug molecule solubility with the NRTL-SAC model. Computer-Aided Chemical Engineering, 21, 859–864. doi.org
- Sheikholeslamzadeh, E.; Rohani, S. Solubility Prediction of Pharmaceutical and Chemical Compounds in Pure and Mixed Solvents Using Predictive Models. Ind. Eng. Chem. Res. 2012, 51 (1), 464–473.
- Islam, M. R.; Chen, C.-C. COSMO-SAC Sigma Profile Generation with Conceptual Segment Concept. Ind. Eng. Chem. Res. 2015, 54 (16), 4441–4454. DOI: 10.1021/ie503829b (published online November 25, 2014)
- ACS: Chen, C.-C.; Song, Y. Solubility Modeling with a Nonrandom Two-Liquid Segment Activity Coefficient Model. Ind. Eng. Chem. Res. 2004, 43 (26), 8354–8362. https://doi.org/10.1021/ie049463u



## Connection to UC Berkeley CHMENG 141

| Course topic | Application |
| --- | --- |
| 3. Fundamental equations of thermodynamics | Chemical potential is the partial molar Gibbs energy. |
| 10–11. Fluid mixtures and nonideality | The activity coefficient gives the departure from ideal-solution behavior. |
| 12. Chemical potential and fugacity | Liquid activity is the product of mole fraction and activity coefficient. |
| 13. Phase equilibria | Saturation occurs when the solute has the same chemical potential in the crystal and the liquid. A solute with two solvents forms a ternary liquid, and the same equilibrium condition applies. |

## Liquid-phase nonideality
å
At constant temperature and pressure, the chemical potential of component $i$ is its partial molar Gibbs energy. Using the pure liquid at the same temperature and pressure as the reference state gives

$$
\mu_i^L = \mu_i^{L,*} + RT\ln x_i + RT\ln\gamma_i.
$$

Here $x_i$ is the molecular mole fraction, $\gamma_i$ is the activity coefficient, $R$ is the gas constant, and $T$ is the absolute temperature. The term $RT\ln\gamma_i$ is the partial molar excess Gibbs energy. For an ideal solution, $\gamma_i=1$. The liquid activity is $a_i=x_i\gamma_i$, and the corresponding fugacity is $f_i^L=a_i f_i^{L,*}$.

## How NRTL-SAC calculates the activity coefficient

Each solute or solvent is represented by four dimensionless conceptual segment descriptors $(X,Y^-,Y^+,Z)$. These describe hydrophobic, polar attractive, polar repulsive, and hydrophilic surface character, respectively. The signs on the polar descriptors label the segment types. The descriptor values are generally identified from experimental data.

Let $r_{m,i}$ be the amount of segment type $m$ assigned to component $i$. The bulk fraction of that segment type in the mixture is

$$
\theta_m = \frac{\sum_i x_i r_{m,i}}
{\sum_i x_i \sum_k r_{k,i}}.
$$

The model adds two contributions to $\ln\gamma_i$.

- The **combinatorial contribution** accounts for how differences in effective molecular size affect the entropy of mixing.
- The **residual contribution** accounts for interactions between segment types. The local segment distribution can differ from the bulk distribution because some contacts are favored or disfavored. The model compares segment interactions in the mixture with those in the pure-liquid reference state.

## Solid–liquid equilibrium

For a specified pure crystalline form of solute $s$ in equilibrium with one liquid phase,

$$
\mu_s^{\mathrm{solid}}
= \mu_s^{L,*} + RT\ln(x_s^{\mathrm{sat}}\gamma_s^{\mathrm{sat}}).
$$

Rearranging gives

$$
\ln x_s^{\mathrm{sat}} + \ln\gamma_s^{\mathrm{sat}}
= \ln K_{\mathrm{sp}}
= \frac{\mu_s^{\mathrm{solid}}-\mu_s^{L,*}}{RT}.
$$

In this formulation, $K_{\mathrm{sp}}$ is the dimensionless activity of the neutral solute at saturation. The pure-liquid reference state can be hypothetical below the melting point. When the heat-capacity difference between the solid and liquid is neglected, the fusion relation is

$$
\ln K_{\mathrm{sp}} \approx
-\frac{\Delta H_{\mathrm{fus}}}{R}
\left(\frac{1}{T}-\frac{1}{T_m}\right),
$$

where $T_m$ is the melting temperature and $\Delta H_{\mathrm{fus}}$ is the molar enthalpy of fusion at $T_m$. The two-solvent calculation uses the tabulated `ln_Ksp` at the temperature listed for each solute case.

## Two-solvent calculation

The solver takes the solvent-only mole fraction $z_A=n_A/(n_A+n_B)$ as an input. For each trial solute mole fraction $x_s$, it constructs the full liquid composition

$$
(x_s,x_A,x_B) = \bigl(x_s,(1-x_s)z_A,(1-x_s)(1-z_A)\bigr).
$$

For example, a 60:40 solvent blend and a trial $x_s=0.10$ give full liquid mole fractions $(0.10,0.54,0.36)$. The solver evaluates $\ln\gamma_s$ at that full composition and uses Brent’s method to find a root of

$$
F(x_s)=\ln x_s+\ln\gamma_s(x_s,x_A,x_B)-\ln K_{\mathrm{sp}}.
$$

The root gives the predicted saturation mole fraction. Repeated evaluation is necessary because $\gamma_s$ depends on both the solvent ratio and the unknown solute mole fraction.

## References

- Smith, J. M., Van Ness, H. C., and Abbott, M. M. (2005). *Introduction to Chemical Engineering Thermodynamics*, UC Berkeley CHMENG 141 edition.
- Chen, C.-C., and Song, Y. (2004). *Solubility Modeling with a Nonrandom Two-Liquid Segment Activity Coefficient Model*. [DOI](https://doi.org/10.1021/ie049463u)
- Chen, C.-C., and Crafts, P. A. (2006). *Correlation and Prediction of Drug Molecule Solubility in Mixed Solvent Systems with the Nonrandom Two-Liquid Segment Activity Coefficient (NRTL-SAC) Model*. [DOI](https://doi.org/10.1021/ie051326p)


# Thermodynamic Model Selection and Code Analysis: NRTL-SAC

* **Notebook:** `New_NRTL_SAC_Two_Solvent_Systems.ipynb`
* **Application:** Pharmaceutical API solubility prediction, solvent screening, and mixed-solvent selection using the NRTL-SAC thermodynamic model.

---

## 1. Define the Goal and System

### 1.1 Clarify the target

The primary objective is to predict solid–liquid equilibrium (SLE) between a crystalline API and a liquid solvent or solvent mixture.

The model calculates:

* Saturated API mole fraction, $x_s^{\mathrm{sat}}$.
* API activity coefficient, $\gamma_s$.
* Solubility in pure solvents and binary solvent mixtures.
* Experimental prediction accuracy.
* Numerical solver convergence and robustness.

The thermodynamic equilibrium condition is:


$$\mu_s^{\mathrm{solid}}=\mu_s^{\mathrm{liquid}}$$

which leads to:


$$\boxed{x_s\gamma_s=K_{\mathrm{sp}}(T)}$$

| Thermodynamic calculation | Included in code? |
| --- | --- |
| Solid–liquid equilibrium (SLE) | Yes |
| Vapor–liquid equilibrium (VLE) | No |
| Liquid–liquid equilibrium (LLE) | No |
| Activity coefficients | Yes |
| Entropy of mixing | Implicitly |
| Enthalpy of fusion | Section 7 |
| Heat of mixing | No |
| Reaction equilibrium | No |
| Crystallization kinetics | No |

### 1.2 Draw the system boundary
<img width="636" height="489" alt="Screenshot 2026-12-10 at 2 23 32 PM" src="https://github.com/user-attachments/assets/e6c8a5c8-24c8-4605-8d5a-0c0b9efa0672" />


The model represents an equilibrium solid–liquid system (API + Solvent, with possible heat exchange) rather than a continuous-flow process.

| System characteristic | Model assumption |
| --- | --- |
| System boundary | Conceptually closed equilibrium system |
| Solid phase | Pure crystalline API |
| Liquid phase | API dissolved in one or two solvents |
| Mass transfer | Dissolution and precipitation at equilibrium |
| External mass flow | Not modeled |
| Heat transfer | Not explicitly calculated |
| Mechanical work | Not modeled |
| Chemical reaction | None |
| Time dependence | None |
| Equilibrium condition | Equal API chemical potential in both phases |

**Although the system may exchange heat to maintain a constant temperature, the notebook does not solve an energy balance.**

### 1.3 Pin down operating ranges

| Operating variable | Range in code |
| --- | --- |
| Temperature | 298.15 K for most APIs; 308.15 K for morphine |
| Pressure | Not explicitly specified or modeled |
| API mole fraction | $10^{-25}$ to $1 - 10^{-12}$ |
| Binary solvent composition | 0–100 mol% |
| Number of solvents | 36 in main database |
| Pharmaceutical compounds | 15 |
| API parameter sets | 16, including two aspirin fits |
| Pure-solvent calculations | 576 |
| Default mixed-solvent scan | 21 composition points |

> **Limitation:** The model is primarily an isothermal equilibrium solubility model. High-pressure effects, critical phenomena, and temperature-dependent interactions are not addressed by the main implementation.

---

## 2. Classify Chemistry and Phases

### 2.1 Identify species

The notebook contains several pharmaceutical compounds with different molecular characteristics.

| Chemical category | Examples in code | Important interactions |
| --- | --- | --- |
| Carboxylic acids | Aspirin, benzoic acid | Hydrogen bonding, polarity, possible ionization |
| Aromatic amino acids | *p*-Aminobenzoic acid | Acid–base interactions, hydrogen bonding |
| Steroidal compounds | Testosterone, estriol, estrone, hydrocortisone | Hydrophobicity, hydroxyl interactions |
| Alkaloids and basic drugs | Morphine, ephedrine, lidocaine | Hydrogen bonding, possible protonation |
| Other pharmaceuticals | Theophylline, piroxicam, haloperidol | Complex polar and hydrophobic interactions |
| Nonpolar organic compounds | Camphor | Dispersion forces |

The solvents can also be classified by their molecular interaction properties:

| Solvent class | Examples | Interaction properties |
| --- | --- | --- |
| **Nonpolar solvents** | Hexane, heptane, cyclohexane, toluene | Dominated by hydrophobic and dispersion interactions. |
| **Polar protic solvents** | Water, methanol, ethanol, isopropanol | Capable of donating hydrogen bonds. |
| **Polar aprotic solvents** | Acetone, DMSO, DMF, acetonitrile, THF | Strong dipolar or hydrogen-bond-accepting interactions without conventional protic hydrogen-bond donation. |
| **Halogenated solvents** | Dichloromethane, chloroform, chlorobenzene | Varying polarity and polarizability. |

### 2.2 Classification using NRTL-SAC

Rather than explicitly representing each functional group, NRTL-SAC characterizes molecular interaction behavior using four conceptual segments:

* **$X$ (Hydrophobic):** Nonpolar molecular characteristics.
* **$Z$ (Hydrophilic):** Water-affine molecular characteristics.
* **$Y^-$ (Polar attractive):** Conceptual polar interaction segment.
* **$Y^+$ (Polar repulsive):** Conceptual polar interaction segment.

**Example Descriptor Values:**

| Component | $X$ | $Y^-$ | $Y^+$ | $Z$ |
| --- | --- | --- | --- | --- |
| Aspirin_14 | 0.103 | 0 | 1.160 | 0.777 |
| Aspirin_4 | 0.039 | 0 | 1.372 | 0.799 |
| Acetone | 0.131 | 0.109 | 0.513 | 0 |
| Hexane | 1.000 | 0 | 0 | 0 |
| Water | 0 | 0 | 0 | 1.000 |

These descriptors allow the model to estimate solute–solvent interactions without fitting an individual binary interaction parameter for every API–solvent pair.

### 2.3 Anticipate phase behavior

| Phase behavior | Expected possibility | Code treatment |
| --- | --- | --- |
| API dissolution | Yes | Included |
| API precipitation | Yes | Saturation equilibrium included |
| Solvent–solvent phase separation | Possible | Not explicitly calculated |
| API polymorphism | Possible | Fixed solid form assumed |
| API ionization | Possible | Not included |
| Salt formation | Possible | Not included |
| Solvate or hydrate formation | Possible | Not included |
| Supersaturation | Possible | Not kinetically modeled |
| Solvent evaporation | Possible | Not included |

The code assumes a single homogeneous liquid phase in equilibrium with a pure solid API. However, the notebook finds three mathematical equilibrium roots for two systems:

| System | Roots found | Lowest API mole fraction |
| --- | --- | --- |
| Ephedrine–water | 3 | 0.006473 |
| Lidocaine–water | 3 | 0.000300 |

These results indicate that the mathematical equilibrium equation may have multiple solutions. A Gibbs free energy minimization or tangent-plane-distance stability test is needed before identifying the physically stable equilibrium. Simply selecting the lowest root is not sufficient to establish phase stability.

---

## 3. Pick a Model Family

### 3.1 Comparison of thermodynamic models

| Model | Model family | Suitable applications | Suitability for this project |
| --- | --- | --- | --- |
| Peng–Robinson | Equation of state | Hydrocarbons, high-pressure VLE | Low |
| SRK | Equation of state | Natural gas and light hydrocarbons | Low |
| Wilson | Activity coefficient | Nonideal liquid mixtures without liquid splitting | Moderate |
| NRTL | Activity coefficient | Nonideal polar liquids, VLE and LLE | High, if interaction data are available |
| UNIQUAC | Activity coefficient | Molecular size and interaction differences | High |
| UNIFAC | Group contribution | Predictive liquid-phase thermodynamics | High |
| **NRTL-SAC** | **Conceptual segment activity coefficient** | **Pharmaceutical solubility and solvent screening** | **Very high** |
| COSMO-RS | Quantum chemistry-based thermodynamics | Molecular solubility and solvent screening | High |
| PC-SAFT | Statistical thermodynamics | Associating fluids, polymers and complex mixtures | High |
| eNRTL | Electrolyte activity coefficient | Ionization, salts and electrolyte solutions | High when ionic species are present |

### 3.2 Why NRTL-SAC is selected

<img width="1115" height="708" alt="Screenshot 2026-12-10 at 4 14 47 PM" src="https://github.com/user-attachments/assets/81cbfaad-9f2c-4de7-a399-053c5d4a1d05" />


The principal challenge in pharmaceutical solvent screening is the limited availability of experimental solubility data and binary interaction parameters.

For conventional NRTL, each molecular pair generally requires interaction parameters. For NRTL-SAC, each molecule is characterized by four fitted conceptual segment descriptors:


$$\mathbf{r}_i=[X_i,Y_i^-,Y_i^+,Z_i]$$

These descriptors are combined with a common segment-level interaction matrix:

* **Conventional NRTL:** Requires interaction parameters for individual API–solvent pairs.
* **NRTL-SAC:** Reuses molecular descriptors and common interaction parameters to screen many solvents.

For conventional NRTL, representing one API in 36 solvents could require up to 72 directional API–solvent interaction parameters, excluding solvent–solvent interactions and any additional fitted parameters. In NRTL-SAC, the API is represented by four molecular descriptors, provided the solvent descriptors and shared interaction matrix are already available. This reduces the amount of experimental calibration data required.

### 3.3 Thermodynamic equations implemented in the code

The NRTL-SAC model calculates the activity coefficient as:


$$\boxed{\ln\gamma_i = \ln\gamma_i^C + \ln\gamma_i^R}$$

| Model contribution | Equation or parameter | Physical meaning |
| --- | --- | --- |
| Ideal mixing | $RT\ln x_i$ | Ideal configurational entropy |
| Combinatorial | $RT\ln\gamma_i^C$ | Molecular size-related configurational contribution |
| Residual | $RT\ln\gamma_i^R$ | Nonrandom molecular interaction free energy |
| Solid-state contribution | $-RT\ln K_{\mathrm{sp}}$ | Gibbs free energy of fusion |

#### Combinatorial contribution

$$\ln\gamma_i^C = \ln\left(\frac{R_i}{\bar{R}}\right) + 1 - \frac{R_i}{\bar{R}}$$

where:


$$R_i=\sum_k r_{ki}, \qquad \bar{R}=\sum_i x_i R_i$$

**Code implementation:**

```python
ratio = pure_size / mixed_size
ln_gamma_C = np.log(ratio) + 1 - ratio

```

#### Residual contribution

$$\ln\gamma_i^R = \sum_k r_{ki} \left[L_k(\mathbf{z}) - L_k(\mathbf{z}^{(i)})\right]$$

**Code implementation:**

```python
residual = (
    self.segment_ln_gamma(z) - pure_segment_term
) @ component

```

#### Solid–liquid equilibrium

$$\boxed{\ln x_s + \ln\gamma_s^C + \ln\gamma_s^R = \ln K_{\mathrm{sp}}}$$

The numerical solver adjusts the API concentration until this condition is satisfied.

### 3.4 Are enthalpy and entropy included?

| Thermodynamic contribution | Included? | Implementation |
| --- | --- | --- |
| Ideal API mixing entropy | Yes | $\ln x_s$ |
| Ideal solvent mixing entropy | Implicitly | Multicomponent mixing formulation |
| Nonideal configurational entropy | Yes | Combinatorial activity coefficient |
| Molecular interaction free energy | Yes | Residual activity coefficient |
| API fusion enthalpy | Implicitly | $K_{\mathrm{sp}}$ in main model |
| API fusion entropy | Implicitly | $K_{\mathrm{sp}}$ in main model |
| Temperature-dependent excess enthalpy | No explicit model | Constant interaction parameters |
| Absolute entropy of pure species | No | Not required for this equilibrium calculation |
| Heat capacity correction | No | Neglected |

NRTL-SAC is fundamentally an excess Gibbs free energy model. It does not explicitly separate every enthalpy and entropy contribution.

---

## 4. Check Parameters and Simplify

### 4.1 Verify molecular and interaction parameters

The notebook requires five major groups of thermodynamic parameters:

| Parameter | Variable in code | Purpose |
| --- | --- | --- |
| API molecular descriptors | `SOLUTE_CASES` | Characterize API interactions |
| Solvent molecular descriptors | `SOLVENTS` | Characterize solvent interactions |
| Segment interaction parameters | `TAU` | Represent relative segment interaction energies |
| Nonrandomness parameters | `ALPHA` | Represent local composition effects |
| Solid saturation activity | `ln_Ksp` | Represent solid-state equilibrium |

#### A. API parameter consistency

Aspirin is represented using two calibration cases:

| Parameter | `Aspirin_14` | `Aspirin_4` |
| --- | --- | --- |
| Calibration solvents | 14 | 4 |
| $X$ | 0.103 | 0.039 |
| $Y^-$ | 0 | 0 |
| $Y^+$ | 1.160 | 1.372 |
| $Z$ | 0.777 | 0.799 |
| $\ln K_{\mathrm{sp}}$ | −2.630 | −2.582 |
| Reported RMSE | 0.506 | 0.533 |

The original calibration solvent identities are not established by the notebook. The broader calibration in `Aspirin_14` may improve transferability across chemically different solvents, but this must be tested experimentally.

#### B. Solvent parameter consistency

Based on the comparison with the updated Table 1:

* **Consistent:** 14 solvents (38.9%)
* **Inconsistent:** 22 solvents (61.1%)

Major discrepancies include:

| Solvent | Affected descriptor | Code | Updated Table 1 |
| --- | --- | --- | --- |
| DMSO | $Y^-$ | 2.890 | 1.114 |
| Dichloromethane | $Y^+$ | 1.262 | 0.427 |
| 1,2-Dimethoxyethane | $Y^+$ | 0.858 | 0.077 |
| 1-Octanol | $Y^+$ | 0.624 | 0 |
| DMSO | $X$ | 0.532 | 0 |
| Ethylene glycol | $Z$ | 0.338 | 0.852 |
| Isopropanol | $Z$ | 0.353 | 0.636 |

The different solvent descriptors could significantly affect activity coefficients and predicted solubility. However, updated parameters should not be substituted independently without checking their compatibility with the segment rix and API calibration parameters.

#### C. Interaction parameter matrix

<img width="832" height="701" alt="Screenshot 2026-12-10 at 4 15 49 PM" src="https://github.com/user-attachments/assets/b60e698d-f229-4951-a4c3-caa3c9eb2ef8" />


The main code uses the directional NRTL-SAC segment rix (rows and columns correspond to the conceptual segments; the matrix is not symmetric):


$$\tau = \begin{bmatrix} 0 & 1.643 & 1.643 & 6.547 \\ 1.834 & 0 & 0 & -2.000 \\ 1.834 & 0 & 0 & 2.000 \\ 10.949 & 1.787 & 1.787 & 0 \end{bmatrix}$$

The nonrandomness parameter matrix is:


$$\alpha = \begin{bmatrix} 0 & 0.2 & 0.2 & 0.2 \\ 0.2 & 0 & 0 & 0.3 \\ 0.2 & 0 & 0 & 0.3 \\ 0.2 & 0.3 & 0.3 & 0 \end{bmatrix}$$

The NRTL weighting matrix is calculated as:


$$G_{jk} = \exp(-\alpha_{jk}\tau_{jk})$$

```python
self.G = np.exp(-alpha * self.tau)
self.G_tau = self.G * self.tau

```

A major inconsistency in the notebook architecture is that Section 7 uses a different rix from the main model. Ideally, the code should maintain one internally consistent, appropriately sourced set of:

* API molecular descriptors.
* Solvent molecular descriptors.
* Segment interaction parameters.
* Nonrandomness parameters.
* Solid-state equilibrium parameters.

### 4.2 Identify simplifying assumptions

| Assumption | Reason | Potential limitation |
| --- | --- | --- |
| Isothermal conditions | Simplifies equilibrium calculations | Cannot directly predict cooling crystallization |
| Pressure-independent equilibrium | Simplifies liquid activity calculations | Unsuitable for high-pressure applications without verification |
| Single liquid phase | Simplifies SLE problem | Cannot detect liquid–liquid phase separation |
| Pure solid API | Simplifies solid chemical potential | Cannot represent mixed solids |
| Fixed API polymorph | Single solid-state free energy | Different crystal forms may have different solubilities |
| Molecular API species | Avoids electrolyte equilibria | Cannot account for pH-dependent ionization |
| Constant $\tau$ and $\alpha$ | No temperature-dependent interaction fitting | Limits temperature extrapolation |
| Fixed $K_{\mathrm{sp}}$ at specified temperature | Avoids requiring fusion properties | Cannot predict full temperature–solubility curves |
| Thermodynamic equilibrium | No mass-transfer coefficients required | Cannot predict dissolution time or crystallization kinetics |

### 4.3 Select the numerical solver

After selecting the thermodynamic model, the next step is determining how to solve its equilibrium equation:


$$F(x_s) = \ln x_s + \ln\gamma_s(x_s) - \ln K_{\mathrm{sp}} = 0$$

| Solver | Governing update | Main advantage | Main limitation |
| --- | --- | --- | --- |
| Fixed point | $x_{k+1} = K_{\mathrm{sp}} / \gamma_s(x_k)$ | Simple and efficient | May diverge |
| Relaxed fixed point | $x_{k+1} = (1-\omega)x_k + \omega K_{\mathrm{sp}} / \gamma_s(x_k)$ | Can improve stability | Often slower |
| Newton | $y_{k+1} = y_k - f(y_k) / f'(y_k)$ | Rapid local convergence | Sensitive to initial guess and derivative |
| **Brent** | **Bracketing and interpolation** | **Robust convergence for a valid bracket** | **Requires finding brackets** |

The code selects **Brent** as the main prediction solver. It solves the equation in logarithmic coordinates:


$$y = \ln x_s$$

$$f(y) = y + \ln\gamma_s(e^y) - \ln K_{\mathrm{sp}}$$

This is useful because the API solubility can vary by many orders of magnitude across solvents.

**Numerical Settings** *(numerical parameters, not physical thermodynamic properties)*:

| Setting | Value |
| --- | --- |
| Initial guess for iterative methods | 0.05 |
| Equilibrium residual tolerance | $10^{-10}$ |
| Brent root absolute tolerance in $y$ | $10^{-13}$ |
| Newton finite-difference step, normally | $10^{-5}$ |
| Fixed-point relaxation factor | 0.5 |
| Maximum iterative updates | 200 |
| Maximum Newton backtracking attempts per update | 30 |

---

## 5. Test and Validate

### 5.1 Run thermodynamic sanity checks

The notebook implements several useful verification tests:

* **Test A: Ideal-solution limit** — *Passed*
If there are no nonideal interactions ($\gamma_s = 1$), then $x_s^{\mathrm{sat}} = K_{\mathrm{sp}}$. The notebook tests an ideal system with $K_{\mathrm{sp}} = 0.08$ and confirms that the numerical solver returns $x_s = 0.08$.
* **Test B: Pure-component reference state** — *Passed*
At the pure liquid component limit ($x_i = 1$), the activity coefficient must satisfy $\gamma_i = 1$ (or $\ln\gamma_i = 0$). This verifies that the pure-component reference-state subtraction is correctly implemented.
* **Test C: Identical molecular descriptors** — *Passed*
If the API and solvent have identical segment descriptor vectors, the model should give $\ln\gamma_i = 0$ at every composition. The code verifies this using identical acetone descriptors.
* **Test D: Mixed-solvent material balance** — *Passed*
For one API and two solvents, $x_s + x_A + x_B = 1$. The notebook confirms that the calculated compositions sum to unity.
* **Test E: Mixed-solvent endpoints** — *Passed*
A binary solvent model must recover pure-solvent behavior at its endpoints:

$$\left.x_s^{\mathrm{sat}}\right\vert{}_{z_A=0} = x_{s,B}^{\mathrm{sat}}, \qquad \left.x_s^{\mathrm{sat}}\right\vert{}_{z_A=1} = x_{s,A}^{\mathrm{sat}}$$



The notebook checks that the acetone–water blend endpoints match the corresponding pure-water and pure-acetone calculations.

### 5.2 Validate numerical convergence

The saved notebook results provide the following solver performance across all 576 API–solvent combinations:

| Solver | Convergence rate | Converged | Matched lowest Brent root | Median function evaluations |
| --- | --- | --- | --- | --- |
| **Brent** | **100.00%** | **576** | **576** | **606** |
| Relaxed fixed point | 99.83% | 575 | 575 | 40 |
| Newton | 99.65% | 574 | 572 | 13 |
| Fixed point | 99.13% | 571 | 571 | 9 |

Brent's largest absolute equilibrium residual is $3.51\times10^{-14}$. This indicates excellent numerical convergence within the tested domain. However, the finite root-search grid can miss closely spaced roots or roots without a sign change. Furthermore, numerical convergence does not establish global phase stability.

### 5.3 Validate against experimental measurements

The code evaluates its predictions using logarithmic RMSE:


$$\boxed{\mathrm{RMSE}_{\ln x} = \sqrt{\frac{1}{N} \sum_{j=1}^{N} \left(\ln\frac{x_{j,\mathrm{pred}}}{x_{j,\mathrm{exp}}}\right)^2}}$$

RMSE answers whether the calculated solubilities reproduce real experimental behavior. The notebook also compares NRTL-SAC against an ideal-solution baseline ($x_{\mathrm{ideal}} = K_{\mathrm{sp}}$):

| API | NRTL-SAC RMSE | Ideal RMSE | RMSE reduction | Error factor |
| --- | --- | --- | --- | --- |
| Aspirin_14 | 0.464 | 2.392 | 80.6% | 1.59× |
| Aspirin_4 | 0.519 | 2.416 | 78.5% | 1.68× |
| Benzoic acid | 0.129 | 2.746 | 95.3% | 1.14× |
| *p*-Aminobenzoic acid | 1.003 | 3.881 | 74.2% | 2.73× |

*(Note: Lower Log RMSE is better.)*

These results demonstrate the importance of nonideal molecular interactions in pharmaceutical solubility prediction. Nevertheless, *p*-aminobenzoic acid has relatively poor prediction accuracy even though its numerical solver converges. This suggests a need to investigate thermodynamic parameters and model assumptions rather than simply changing the numerical solver.

### 5.4 Validate mixed-solvent predictions

The notebook predicts aspirin solubility in acetone–water blends:

| Solvent mixture | Predicted solubility |
| --- | --- |
| Pure water | 0.5832 mol% |
| 50 mol% acetone | 8.8328 mol% |
| 85 mol% acetone | 11.2619 mol% |
| Pure acetone | 10.8555 mol% |

The model predicts a cosolvency effect, with approximately 3.7% greater solubility at the best sampled mixture than in pure acetone.

> **Validation limitation:** Experimental mixed-solvent solubility data have not been used to verify this result. Pure-solvent validation alone cannot establish mixed-solvent prediction accuracy.

### 5.5 Iterate and improve the model

| Priority | Current limitation | Recommended improvement |
| --- | --- | --- |
| **P1** | 22 inconsistent solvent descriptor sets | Establish a consistent, updated parameter database |
| **P1** | Two different thermodynamic implementations | Consolidate the main and legacy models |
| **P1** | Multiple equilibrium roots | Implement Gibbs free energy phase-stability analysis |
| **P2** | Unknown overlap between calibration and validation data | Establish an independent test dataset |
| **P2** | No experimental binary-solvent validation | Collect mixed-solvent solubility measurements |
| **P2** | Limited temperature dependence | Introduce temperature-dependent solid and liquid parameters |
| **P2** | API ionization neglected | Incorporate pH, $\mathrm{p}K_a$ and electrolyte modeling where relevant |
| **P3** | Four descriptors fitted from five observations | Expand calibration and perform parameter sensitivity analysis |
| **P3** | No process design calculation | Add solvent mass balance and crystallization yield calculations |

---

## Overall Model Evaluation

| Thermodynamic model selection criterion | Assessment |
| --- | --- |
| Goal and system definition | Appropriate |
| Chemistry classification | Appropriate for neutral molecular species |
| Thermodynamic model selection | Appropriate |
| Molecular parameter consistency | Requires improvement |
| Entropy and interaction representation | Appropriate for isothermal SLE |
| Numerical solver implementation | Strong |
| Experimental pure-solvent validation | Partial |
| Mixed-solvent validation | Required |
| Phase-stability analysis | Missing |
| Industrial process design readiness | Preliminary |

NRTL-SAC is an appropriate thermodynamic model for this pharmaceutical solvent screening application. The activity coefficient equations and numerical solvers are well structured. The most important next improvements are parameter consistency, independent experimental validation, and phase-stability analysis, rather than further tightening numerical solver tolerances.

The notebook is currently best regarded as a thermodynamic solvent-screening and preliminary crystallization process development tool, rather than a fully validated industrial crystallization simulator.

