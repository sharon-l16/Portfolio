---
layout: default
title: "Pedestrian Truss Bridge"
permalink: /projects/statics-truss-bridge/
---

## ENGRD 2020 Statics Portfolio

I designed and analyzed a 12 m pedestrian truss bridge, then reduced the modeled mass of its two steel side trusses by 23.3%. I kept larger tubes in the top chord and end diagonals and used smaller tubes elsewhere. The final iteration weighed 338.7 kg, with a minimum factor of safety of 4.88 and a maximum vertical joint deflection of 1.82 mm in the planar model.

<img width="1113" height="433" alt="image" src="https://github.com/user-attachments/assets/d6c09023-f853-49de-a46a-de5bc554c080" />
**Figure 1.** *Side elevation of the selected truss (Iteration 2). The bridge uses two identical side trusses spaced 2.0 m apart.*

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

## Design Comparison

| Design | Square steel tube sizes | Combined mass of both side trusses |
| --- | --- | ---: |
| Iteration 1 · Baseline | 60 × 60 × 3 mm throughout | 441.6 kg |
| Iteration 2 · Selected | 60 × 60 × 3 mm for AF, FG, GH, and HE. 40 × 40 × 3 mm elsewhere. | 338.7 kg |

Iteration 2 saved **102.9 kg (23.3%)**. Euler buckling of end diagonals AF and HE governed the minimum factor of safety of **4.88**, above the required **2.0**. The maximum vertical joint deflection was **1.82 mm**, below the **25 mm** limit. The mass comparison covers the two side trusses and excludes the deck and connections.

[View my drawings and calculations (PDF)]({{ '/assets/statics-truss-calculations.pdf' | relative_url }})
