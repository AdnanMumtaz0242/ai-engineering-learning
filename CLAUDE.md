# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

---

## Project conventions (SK ENF thermal / pyrolysis work)

Applies to heat-transfer, M&H balance, sizing, CFD and plant-data work for the
SK ENF chain: TGA → 5 L PGA → 40 L modular PGA → 1 TPD pilot → 60 TPD commercial.
Where these rules and the general guidelines above disagree, the resolutions
below take precedence.

### Units
- SI throughout (Pa, W, J, kg, m, s). Report temperatures in °C.
- Absolute temperature is required inside σT⁴, ideal-gas ρ = pM/(RT),
  β = 1/T_f, (T_b/T_w)^n property corrections and Arrhenius kinetics.
  Compute those in K internally, label it, and report the result in °C.
  Temperature *differences* (ΔT, LMTD) are identical in °C and K.
- Vendor/plant units (kgf/cm², bar(g), kcal/h, Nm³/h) are converted at input
  with the factor shown. For Nm³/h state the reference (0 °C, 101.325 kPa).

### What "done" means for an engineering result
These are part of the request, not extra features (overrides "Simplicity First"):
1. Hand calculation first (Incropera / Kern / NPTEL, with equation number and
   validity range); code must reproduce it (≤ 0.5 %).
2. Step-by-step working, then an independent validation check
   (energy-balance closure, order-of-magnitude, or second correlation).
3. Max–Min bounds on every reported number, not a single point.
   - Check that the Max and Min corner cases are physically consistent
     (correlated inputs such as feed rate and moisture must not be stacked
     independently).
   - With > 3 uncertain inputs, also report a statistical spread
     (root-sum-square or Monte Carlo) beside the Max–Min envelope.
4. Variability: if the quantity changes during operation (heat-up,
   devolatilisation peak, fouling, load swings), show the time-varying
   behaviour. If a steady value is legitimate, say why in one line.
5. Scale: state which scale the input data comes from and what anchors any
   extrapolation.
6. CAPEX only when sizing equipment for 1 TPD or 60 TPD, as an AACE
   Class 5/4 estimate with its accuracy range and cost source.

### Session efficiency
- One mandatory stop gate: the hand calculation for a correlation not yet
  implemented and tested. Otherwise state assumptions, label them, and proceed.
- Reusable correlations live in a module with tests; one-off scenario scripts
  or notebooks may stay single-use but must import those modules, never
  re-implement a correlation inline.
- Validity-range and regime checks are not "impossible scenarios": always keep them.
