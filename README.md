# Cardiovascular Blood-Volume Model in LTspice

## Model and implementation

The LTspice schematic reproduces the blood-volume block of the lumped-parameter study. It uses three 1 F capacitors as state integrators. Dependent current sources implement the derivatives and dependent voltage sources implement the algebraic states.

| Node | Definition |
|---|---|
| U | Infusion input, ramping to 0.06 at 30.1 and ending at 60.1 on the simulation time axis |
| V | Hemorrhage input, ramping to 0.025 at 10.1 and ending at 25.1 |
| r_U | Infusion reference state with derivative $A_U r_U+U/(1+\alpha_U)$ |
| r_V | Hemorrhage reference state with derivative $A_V r_V-V/(1+\alpha_V)$ |
| r_BV | Sum $r_U+r_V$ |
| q | Fluid exchange $K_P(BV-BV_0-r_{BV})$ |
| BV | Volume state with derivative $U-V-q$ and initial volume of 2.338 L |

The released schematic uses $\alpha_U=0.3108$, $\alpha_V=0.2193$, $K_P=0.3807$, $A_U=-0.0978$, and $A_V=-0.0069$. Hemorrhage reduces the simulated volume, later infusion raises it, and the fluid-shift term contributes to subsequent relaxation. Circuit time represents the model's time axis.

## Reproduce the results

1. Open circuit.asc in LTspice and run the transient analysis. The schematic sets a duration of 400.
2. Probe U and V for the inputs, r_U, r_V, and r_BV for the reference states, q for exchange, and BV for volume.
3. Open circuit.raw to inspect the supplied schematic run. The operating point and logs are included with the traces.
4. BloodVolume.net is a separate early implementation that uses behavioral integrators, a 180-unit run, a different parameter set, and a different sign in the hemorrhage reference equation. Its results are included with their own filename for comparison.

**Reference.** Chalumuri et al., IEEE Access, 2024. [DOI](https://doi.org/10.1109/ACCESS.2024.3395008)

## Files

- [circuit.asc](circuit.asc) · Executable LTspice capacitor-integrator schematic
- [circuit.raw](circuit.raw) · Saved schematic transient output
- [circuit.op.raw](circuit.op.raw) · Saved schematic operating point
- [circuit.log](circuit.log) · LTspice schematic execution log
- [BloodVolume.net](BloodVolume.net) · Alternate behavioral-integrator netlist
- [BloodVolume.raw](BloodVolume.raw) · Alternate transient output
- [BloodVolume.op.raw](BloodVolume.op.raw) · Alternate operating point
- [BloodVolume.log](BloodVolume.log) · Alternate LTspice execution log
- [Circuit.png](Circuit.png) · LTspice schematic with integrating capacitors
- [one.png](one.png) · Infusion and hemorrhage input profiles
- [rv.png](rv.png) · Hemorrhage reference state
- [ru.png](ru.png) · Infusion reference state
- [rbv.png](rbv.png) · Combined reference state
- [three.png](three.png) · Intercompartmental fluid shift
- [two.png](two.png) · Total blood-volume response
- [project-report.pdf](project-report.pdf) · Project report
- [project-report.tex](project-report.tex) · XeLaTeX source for project report
- [project-report-revision.pdf](project-report-revision.pdf) · Project report revision
- [project-report-revision.tex](project-report-revision.tex) · XeLaTeX source for project report revision
- [model-derivation.pdf](model-derivation.pdf) · Model derivation
- [model-derivation.tex](model-derivation.tex) · XeLaTeX source for model derivation

## Output gallery

**LTspice schematic with integrating capacitors**

![LTspice schematic with integrating capacitors](Circuit.png)

**Infusion and hemorrhage input profiles**

![Infusion and hemorrhage input profiles](one.png)

**Hemorrhage reference state**

![Hemorrhage reference state](rv.png)

**Infusion reference state**

![Infusion reference state](ru.png)

**Combined reference state**

![Combined reference state](rbv.png)

**Intercompartmental fluid shift**

![Intercompartmental fluid shift](three.png)

**Total blood-volume response**

![Total blood-volume response](two.png)
