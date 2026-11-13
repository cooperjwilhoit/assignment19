# Homework Assignment 19: Buckley–Leverett

[![Assignment tests](https://github.com/PGE323M/assignment19/actions/workflows/main.yml/badge.svg)](https://github.com/PGE323M/assignment19/actions/workflows/main.yml)

Develop the Buckley–Leverett saturation-front calculation that will help validate
the multiphase simulator in Assignment 20. Implement only
`BuckleyLeverett.compute_saturation_front()` in `assignment19.py`; all other
methods are supplied. The constructor accepts an input dictionary or the path to
`inputs.yml`. Preserve its existing interface.

The supplied Corey–Brooks relative-permeability model determines fractional water
flow, $f(S)$, as a function of water saturation $S$. Let $S_{wi}$ be the initial
water saturation and $S_{wf}$ the water saturation immediately behind the shock.
Conservation of mass across the front gives

$$
\frac{f(S_{wf})}{S_{wf}-S_{wi}}-\frac{\partial f(S_{wf})}{\partial S}=0.
$$

Solve this nonlinear equation numerically for $S_{wf}$; consider
`scipy.optimize.brenth`. Return the saturation, not the front position or a plot.
Do not hard-code the example's answer: the input properties can change.

`compute_saturation_profile()` supplies the full characteristic profile, which
is not physically admissible until truncated at the shock. The supplied
`plot_saturation_profile(t)` uses your front calculation to produce the correct
profile at dimensionless time `t`. For example, instantiate
`BuckleyLeverett('inputs.yml')` and call `plot_saturation_profile(0.25)`.
You can also inspect `plot_fractional_flow()` and
`plot_full_saturation_profile()` to understand the discontinuity.

![Saturation profile at dimensionless time 0.25](images/saturation_profile.png)

## Work and testing

Use the provided Codespace, or install the dependencies in `environment.yml`.
Read the problem and supplied code, approve a bounded implementation plan, then
implement and review the numerical change. Check your work with

```bash
python -m unittest -v test.py
```

An `OK` result means the public example passes. Check that your method solves
the shock equation for other input properties too. Only `assignment19.py` is a
submission deliverable; supplied code outside the required method is protected.

## Submission

Ask the agent to **“submit assignment 19”** using the supplied submission skill.
Review its plan and approve execution. The skill checks the allowed changes,
runs the configured checks, and submits the reviewed commit. Inspect the final
commit and reported GitHub feedback; pending checks are not a passing result.
