---
layout: default
title: "Pedestrian Truss Bridge"
permalink: /projects/statics-truss-bridge/
---

## ENGRD 2020 Statics Portfolio

I analyzed a 12 m pedestrian bridge with two identical steel side trusses spaced 2.0 m apart. I selected Iteration 2 because it reduced the combined truss-member mass by 23.3%, to 338.7 kg. In the planar truss model, the minimum factor of safety was 4.88 and the maximum vertical joint deflection was 1.82 mm.
## Design Process

My goal was to reduce the mass of the two side trusses while achieving
a factor of safety of at least 2.0 and limiting vertical deflection to
25 mm. I divided the 12 m span into four 3 m panels, used a truss height
of 2.5 m, and modeled each side truss with a pin at one end and a roller
at the other.

I distributed the 30 kN pedestrian load equally between the two side
trusses, applied it at the deck joints, and added member self-weight.
I used the method of joints to calculate the axial forces, checked
the members for yielding and the compression members for Euler
buckling, and used virtual work to calculate vertical deflection.

## Final Design

Iteration 1 used 60 × 60 × 3 mm square steel tubes throughout and had
a combined truss-member mass of 441.6 kg. For Iteration 2, I kept those
tubes in the top chord and end diagonals and used 40 × 40 × 3 mm tubes
elsewhere. I recommend Iteration 2 for the modeled load case because
it meets both limits at a lower mass. Buckling of end diagonals AF
and HE governs the factor of safety. The mass covers the two side
trusses, excluding the deck and connections.

[View my drawings and calculations (PDF)]({{ '/assets/statics-truss-calculations.pdf' | relative_url }})
