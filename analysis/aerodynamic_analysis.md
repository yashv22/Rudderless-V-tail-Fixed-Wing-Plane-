# Aerodynamic Analysis

The aircraft was modeled in OpenVSP and analyzed with VSPAERO.

## Configuration

- Wing airfoil: NACA 4412
- Tail airfoil: NACA 0012
- Angle-of-attack sweep: -10° to +10°
- Reynolds number: 1×10^7

## Report observations

The report describes:
- A largely linear CL-versus-alpha relationship over the tested range.
- A CD-versus-alpha curve with a minimum drag region at slightly positive angle of attack.
- Convergence challenges in VSPAERO that required adjustment of mesh density and checking geometric consistency, particularly around wing-fuselage and tail-fuselage junctions.

See:
`../assets/aerodynamic_coefficients_and_airfoils.png`
