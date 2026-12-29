# COVID-19 RAS–KKS–Inflammation Boolean Network Reduction, Update-Scheme Analysis, and Rule Fitting

This repository contains the code and rule files used to reproduce the Boolean-network analyses for the manuscript:

> **Boolean-network optimization by reduction and rule fitting to unravel inflammation-driven hypertension in COVID-19**  
> Byron Cristian Guzmán Marín, Ailen Dumont Viollaz, Álvaro Toledo-San Martín, Leonardo D. Fernández

The study reconstructs a published 31-node Boolean model (29 regulatory components and 2 phenotype readout nodes) describing the interplay between the Renin–Angiotensin System (RAS), the Kallikrein–Kinin System (KKS), and the inflammatory response in COVID-19-associated blood pressure regulation, reduces it from **31 → 20 → 15 → 7 nodes**, evaluates synchronous and deterministic asynchronous dynamics (across all 47,293 block-sequential update schemes via update-digraph equivalence classes), and applies Boolean rule fitting to remove spurious synchronous limit cycles while preserving the biologically relevant steady states: **Hypotension/Normotension** and **Hypertension**.
