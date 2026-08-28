# Rudderless V-Tail Fixed-Wing Aircraft

> **AE463 — Aeromodel Design & Fabrication | Course Professor: Dr. Pradeep Moise | Aug 2025 – Nov 2025**

Design, fabrication, integration, and flight testing of a **rudderless V-tail fixed-wing aircraft**, exploring the aerodynamic and control implications of replacing the conventional horizontal + vertical tail arrangement with two combined ruddervator surfaces.

![Aircraft at airstrip](assets/aircraft_at_airstrip.png)

## Project Overview

The project followed a complete aircraft development cycle:

```text
Aircraft Requirements
        ↓
OpenVSP Parametric Geometry
        ↓
VSPAERO Aerodynamic Analysis
        ↓
Weight Estimation
        ↓
Airframe Fabrication
        ↓
Electronics Integration
        ↓
Ground Testing
        ↓
Flight Testing
        ↓
CG / Propulsion / Structure Corrections
        ↓
Flight Validation
```

The final report describes a single-propeller aircraft with a V-tail in which the two slanted tail surfaces combine the functions of conventional horizontal and vertical stabilizers. The design used **NACA 4412** for the main wing and **NACA 0012** for the V-tail. fileciteturn13file0L49-L68

---

## 1. Aircraft Configuration

### V-Tail Concept

The aircraft uses two slanted tail surfaces whose control surfaces — **ruddervators** — provide coupled pitch and yaw control.

The motivation was to investigate:

- Reduced wetted area and potentially lower interference drag
- Structural simplification
- V-tail control coupling
- Unconventional flight dynamics
- Flight-control mixing and stabilization

The report specifically identifies the rudderless V-tail and its coupled pitch/yaw control as the central novelty of the aircraft. fileciteturn13file0L64-L79

### Selected Airfoils

| Component | Airfoil |
|---|---|
| Main wing | **NACA 4412** |
| V-tail | **NACA 0012** |

NACA 4412 was selected for its lift characteristics, while the symmetric NACA 0012 was used for the tail surfaces. fileciteturn13file0L59-L63

---

## 2. OpenVSP Design

The aircraft geometry was developed parametrically in **OpenVSP**, followed by aerodynamic analysis using **VSPAERO**. fileciteturn13file0L93-L98

The final model used:

```text
Wing span       1.4 m
Root chord      25 cm
Tip chord       20 cm
Final mass      ~1.4 kg
```

The OpenVSP model included the fuselage, main wing, V-tail, propulsion system, landing gear, and control surfaces. fileciteturn13file0L124-L130

![OpenVSP model](assets/openvsp_isometric_view.png)

![OpenVSP views](assets/openvsp_top_and_side_views.png)

---

## 3. Aerodynamic Analysis

VSPAERO was used to examine aerodynamic behaviour over an angle-of-attack sweep of:

```text
α = -10° to +10°
Re = 1 × 10⁷
```

The primary quantities examined were:

- Total lift coefficient, `CLtot`
- Total drag coefficient, `CDtot`

The report describes a largely linear lift curve over the tested range and a drag curve with a minimum-drag region at slightly positive angle of attack. fileciteturn13file0L159-L180

![Aerodynamic analysis](assets/aerodynamic_coefficients_and_airfoils.png)

### VSPAERO Convergence

A practical challenge was obtaining converged solutions. Mesh density and geometric consistency had to be adjusted, particularly around:

- Wing–fuselage junction
- Tail–fuselage junction

This was an important part of the aerodynamic-analysis workflow rather than simply running a default simulation. fileciteturn13file0L174-L180

---

## 4. Weight Estimation

OpenVSP was used to estimate component geometry and volume. The initial weight estimate used a styrofoam density of **16 kg/m³**.

After avionics and other hardware were installed, the final aircraft mass was approximately:

```text
≈ 1.4 kg
```

fileciteturn13file0L138-L158

---

## 5. Airframe Fabrication

The airframe combined:

- Styrofoam
- Balsa wood
- Carbon-fiber rods
- Balsaply
- Nylon hinges

### Wing

The NACA 4412 profile was transferred to templates and used to hot-wire cut the styrofoam wing. Carbon-fiber rods were embedded as spars, followed by 1.5 mm balsa sheeting.

### Fuselage

The fuselage was carved from 4-inch styrofoam and reinforced internally using balsa formers. A stronger balsaply motor mount was integrated at the nose.

### V-Tail

The NACA 0012 tail surfaces were fabricated using a similar foam-based process. Ruddervators were hinged and fitted with control horns designed for the combined pitch/yaw loading.

fileciteturn13file0L184-L211

---

## 6. Flight-Control Integration

The aircraft used a **Hobbyking KK2.1.5** flight controller.

The electronics included:

- KK2.1.5 flight controller
- Futaba receiver
- Servos for ailerons and ruddervators
- Cobra brushless motor
- 3000 mAh LiPo
- ESC

The KK2.1.5 was configured with its **V-tail mixer**, translating elevator/rudder pilot inputs into the required common-mode and differential ruddervator deflections. fileciteturn13file0L214-L236

---

## 7. Propulsion

The final configuration used an **8×4E propeller**.

During early testing, an oversized propeller caused the motor to draw excessive current and overheat. After replacing the motor, the propeller was selected according to the new motor's specifications.

This was a useful propulsion-integration lesson: **propeller selection must be matched to the motor's allowable operating envelope rather than chosen solely from aircraft-level thrust requirements.** fileciteturn13file0L290-L297

---

## 8. Flight Testing

The final aircraft was tested for:

- Take-off
- Climb-out
- Cruise
- Landing

The report records approximately **20–30 ft of runway** required for take-off, stable pitch/roll behaviour in level flight, effective damping of minor turbulence using KK2.1.5 stabilization, and a controlled landing approach. fileciteturn13file0L267-L276

![Final aircraft in lab](assets/final_aircraft_lab.png)

![Aircraft at airstrip](assets/aircraft_at_airstrip.png)

![Aircraft in flight](assets/aircraft_in_flight.png)

---

## 9. Engineering Troubleshooting

One of the strongest aspects of the project was the iterative flight-testing process.

### Center-of-Gravity Instability

The first flight attempt failed because the CG was too far aft.

The correction was:

```text
Initial CG
    ↓
Aircraft unstable
    ↓
Add modeling-clay ballast to nose
    ↓
Incrementally adjust CG
    ↓
CG balanced near quarter-chord
    ↓
Stable flight
```

The report states that this correction made the aircraft flyable. fileciteturn13file0L277-L289

### Landing Gear Failure

A hard landing caused the main landing gear strut to collapse. The mounting was subsequently reinforced with an internal plywood plate to distribute landing loads. fileciteturn13file0L298-L303

### Dutch Roll

The aircraft exhibited a **Dutch-roll / tail-wagging tendency** during turns due to roll-yaw coupling inherent to the V-tail configuration.

The report explicitly states that this issue was **not resolved** during the project. fileciteturn13file0L304-L306

---

## 10. Final Outcome

The project successfully demonstrated the complete:

**design → aerodynamic analysis → fabrication → electronics integration → flight testing → troubleshooting → flight validation**

cycle of a rudderless V-tail aircraft.

The final report concludes that the aircraft flew successfully, while also highlighting that V-tail configurations introduce additional control complexities requiring appropriate mixing and stabilization. fileciteturn13file0L322-L333

---

## 11. Repository Structure

```text
Rudderless-V-Tail-Fixed-Wing/
│
├── README.md
├── PROJECT_INFO.md
│
├── docs/
│   └── Rudderless_V_Tail_Final_Report.pdf
│
├── assets/
│   ├── openvsp_isometric_view.png
│   ├── openvsp_top_and_side_views.png
│   ├── aerodynamic_coefficients_and_airfoils.png
│   ├── final_aircraft_lab.png
│   ├── aircraft_at_airstrip.png
│   ├── aircraft_in_flight.png
│   └── team_and_aircraft.png
│
├── analysis/
│   └── aerodynamic_analysis.md
│
└── flight_testing/
    ├── README.md
    ├── final_aircraft_lab_photo.png
    ├── aircraft_at_airstrip_photo.png
    ├── aircraft_in_flight_photo.png
    └── team_and_aircraft_photo.png
```

## 12. Bill of Materials

The report's BOM includes the KK2.1.5 flight controller, Cobra 2204 2300 KV motor, 3000 mAh LiPo, carbon-fiber rods, servos, 8×4E and 8×5.5 propellers, balsaply, styrofoam, balsa wood, control-surface hardware, receiver/transmitter, and associated structural materials. fileciteturn13file0L339-L380

---

## Engineering Takeaway

This project provided hands-on experience with an unconventional aircraft configuration where **aerodynamics, stability, control coupling, propulsion, structural design, and flight testing are strongly interconnected**.

The most valuable part was the iterative troubleshooting:

**aerodynamic design → fabrication → first flight → diagnose CG → ballast correction → propulsion failure → propeller correction → structural reinforcement → re-test.**

That makes the project a strong demonstration of practical aircraft design and experimental engineering.
