---
layout: project
title: Automobile Air-Conditioning System Redesign
description: Thermodynamic analysis of converting an automobile air-conditioning system from R-134a to R-1234yf.
technologies:
  - Thermodynamics
  - Refrigeration Systems
  - Engineering Analysis
featured: true
image: /assets/images/refrigerant-cycle.png
imagealt: Diagram of a vapor-compression refrigeration cycle
---
## Project Overview

This project investigates the thermodynamic effects of replacing R-134a with R-1234yf in an automobile air-conditioning system while maintaining the same cooling capacity and operating temperatures.

## Design Requirements

- Evaporator cooling capacity: 6.50 kW
- Evaporator temperature: 5°C
- Condenser temperature: 50°C
- Compressor isentropic efficiency: 75%
- Zero suction superheat
- Zero liquid subcooling
- Isenthalpic expansion valve

## Methodology

Using the supplied refrigerant property tables and thermodynamic energy balances, I determined the operating pressures, thermodynamic state properties, mass flow rate, compressor power, coefficient of performance, and condenser heat-rejection rate.

## Results

| Quantity | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Cooling capacity (kW) | 6.50 | 6.50 | 0% |
| Evaporator pressure (bar abs) | 3.626 | 3.73075 | +2.89% |
| Condenser pressure (bar abs) | 13.189 | 13.023 | -1.26% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -25.18% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | — |
| Compressor power (kW) | 1.79 | 1.98 | +10.61% |
| Cooling COP | 3.63 | 3.29 | -9.37% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.29% |
| Inlet volume flow (m³/h) | 10.19 | 11.68 | +14.62% |
| Compressor pressure ratio | 3.64 | 3.49 | -4.12% |

## Engineering Discussion

The conversion to R-1234yf requires a higher refrigerant mass flow rate due to its lower refrigeration effect per unit mass. The compressor displacement must increase by approximately 14.6% to maintain the same cooling capacity, assuming constant compressor speed and volumetric efficiency.

The expansion valve may also require resizing or adjustment to accommodate the higher mass flow rate and different operating pressures. Increased compressor power and condenser heat rejection must also be considered when redesigning the system.

## Complete Calculations

[View complete thermodynamic analysis and calculations (PDF)]({{ "/assets/refrigerant-conversion.pdf" | relative_url }})

## Course

MAE 2210 — Thermodynamics, Cornell University, Fall 2026.