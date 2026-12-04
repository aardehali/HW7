# HW7 Quest Log
Due: Wed 9 Dec, 13:00

- [ ] M1 The photon's missing polarization
- [ ] M2 An electron in motion
- [ ] M3 The current test
- [ ] M4 Boss: why g = 2

XP: 45 | Level 2 | Badges: none

Progress:
- Kickoff completed (+5 XP for showing up).
- Identified that the transverse polarization epsilon_1 is unchanged as m -> 0.
- Connected the potentially divergent longitudinal polarization to the amplitude M_mu epsilon^mu.
- Identified the Ward identity: p^mu M_mu = 0 (equivalently p_mu M^mu = 0). With upper-index components, this is E M^0 - k M^3 = 0.
- Explained that changing the external photon polarization representative by epsilon^mu -> epsilon^mu + alpha p^mu must leave the complete physical amplitude unchanged (+20 XP for a clear physical explanation).
- Clarified that this does not assume M_mu itself is gauge invariant; the Ward identity constrains the complete amplitude, and need not hold diagram by diagram.
- QUEST_LOG.md committed to GitHub (+10 XP).
- QUEST_LOG.md updated and committed again after the gauge-invariance discussion (+10 XP).

Open question:
What does the first-order expansion of epsilon_L - p/m show after the leading p/m piece is removed, and why does that make the longitudinal contribution harmless?

Next task:
Complete Mission 1's Mathematica checks: transversality, normalization and completeness for all three polarizations, then use Series and Simplify to expand epsilon_L - p/m. Keep the prediction in a text cell before computing.
