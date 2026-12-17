# Common-mode feedback (CMFB)

This section follows pages 16-19 of the EE 610 Assignment 3 report.

It documents:
- Output common-mode definition: Vocm = (Vop + Von)/2
- Resistor-sensed CMFB using an analogLib VCVS
- PMOS bias adjustment through Vbp
- Fully differential folded-cascode schematic and AC gain response
- Resistorless CMFB concept, schematic and differential gain response

The assignment recommends a VCVS gain between 1 and 5 for the resistor-sensed implementation. A gain plot alone does not establish common-mode regulation accuracy or CMFB-loop stability; the report identifies those as additional checks.
