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
