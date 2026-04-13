---
name: aba-program-goals
description: Generate ABA Program Goals tables with STOs, discharge goals, and data grids.
version: 1.0.0
---

# ABA Program Goals Table Generator

Generate professionally formatted Program Goals/Review tables for ABA therapy documentation.

## Required Inputs
1. Behavior name
2. Direction (decrease/increase)
3. Baseline value
4. Unit (count, minutes, or %)

## Instructions
1. Follow the calculation rules below.
2. Format the output using the table template.

### Calculation Reference

#### Decrease Behaviors (Halving Method)
- Target = round(Previous / 2)
- Continue until value <= discharge threshold (default 10)

#### Increase Behaviors (Percentage Ladder)
- Steps: 0% -> 50% -> 75% -> 80% -> 90%+
