---
title: Automobile Air-Conditioning System Redesign
description: Thermodynamic comparison of R-134a and R-1234yf.
technologies: [Thermodynamics, Refrigeration, Engineering Design]
image: /assets/images/refrigeration-cycle.jpg
imagealt: Diagram of a vapor-compression refrigeration cycle
featured: true
---

## Project Overview

The objective of this project is to evaluate the thermodynamic
performance of an automobile air-conditioning system when
transitioning from R-134a to R-1234yf refrigerant. R-1234yf
offers environmental benefits due to its lower global warming
potential, making it an alternative to conventional R-134a
refrigerant.

The redesigned system must maintain the original cooling
capacity, evaporator temperature, and condenser temperature.
Through the application of thermodynamic property tables,
conservation of energy, and vapor-compression refrigeration
cycle analysis, the performance of the two refrigerants is
compared to determine the engineering modifications necessary
for a successful conversion.

This project demonstrates the application of thermodynamic
principles to a practical engineering problem while considering
both environmental sustainability and system energy efficiency.

## Design Requirements

The following operating conditions are maintained for both
refrigerants throughout the analysis.

| Parameter | Value |
|---|---:|
| Cooling capacity | 6.50 kW |
| Evaporator temperature | 5°C |
| Condenser temperature | 50°C |
| Compressor efficiency | 75% |

The primary design requirement is to maintain a cooling
capacity of 6.50 kW while determining how the change in
refrigerant affects the performance and component requirements
of the system.

## System Description and Assumptions

The automobile air-conditioning system operates using a
vapor-compression refrigeration cycle consisting of four
primary components: a compressor, condenser, expansion
valve, and evaporator.

### Refrigiration Cycle

1. **Compression (State 1 to State 2):** Saturated refrigerant
   vapor enters the compressor, where its pressure and
   enthalpy increase through the input of mechanical work.

2. **Condensation (State 2 to State 3):** The refrigerant
   rejects thermal energy to the surrounding environment
   and exits the condenser as a saturated liquid.

3. **Expansion (State 3 to State 4):** The refrigerant passes
   through an expansion valve, reducing its pressure and
   temperature while maintaining constant enthalpy.

4. **Evaporation (State 4 to State 1):** The refrigerant
   absorbs thermal energy from the vehicle interior and
   returns to the compressor as saturated vapor.

### Assumptions

The following assumptions are used to simplify the
thermodynamic analysis:

- The system operates under steady-state conditions.
- Pressure losses throughout the system are negligible.
- Refrigerant enters the compressor as saturated vapor.
- Refrigerant exits the condenser as saturated liquid.
- The expansion valve operates isenthalpically.
- Changes in kinetic and potential energy are negligible.
- Compressor isentropic efficiency remains constant at 75%.
- Compressor rotational speed and volumetric efficiency
  remain unchanged for the displacement comparison.
- All operating pressures are expressed as absolute pressures.

## Part A: Operating Pressures

The operating pressures of the R-1234yf system are determined
using the saturated-temperature worksheet of the supplied
R-1234yf property tables.

### A1. Evaporator Pressure

At an evaporator temperature of 5°C, the saturation
pressure is obtained directly from the property table.


P_1=P_4=P_sat(5°C)

P_e=3.73075 bar


Therefore, the evaporator operates at an absolute pressure
of approximately **3.731 bar**.

### A2. Condenser Pressure

At a condenser temperature of 50°C, the saturation
pressure is obtained directly from the property table.

P_2=P_3=P_sat(50°C)

P_c=13.023 bar

Therefore, the condenser operates at an absolute pressure
of **13.023 bar**.

Interpolation is not necessary for either operating pressure
because both temperatures are explicitly listed in the
supplied saturation table.

### A3. Compressor Pressure Ratio

The compressor pressure ratio is calculated by dividing
the condenser pressure by the evaporator pressure.

**Equation:**

rₚ = P꜀ / Pₑ

**Calculation:**

rₚ = 13.023 / 3.73075

**rₚ = 3.491**

The percentage change relative to the R-134a baseline is:

% Change = [(3.491 − 3.64) / 3.64] × 100

**% Change = −4.10%**


The R-1234yf system operates with a compressor pressure
ratio approximately 4.10% lower than the original system.

## Part B: Thermodynamic States

The thermodynamic properties at each state are determined
using the supplied R-1234yf saturation and superheated
vapor property tables.

### Saturation Properties

| Property | Units | At 5°C | At 50°C |
|---|---|---:|---:|
| Saturation pressure | bar | 3.73075 | 13.023 |
| Saturated liquid enthalpy | kJ/kg | 206.51 | 269.85 |
| Saturated vapor enthalpy | kJ/kg | 366.52 | 391.98 |
| Saturated liquid entropy | kJ/(kg·K) | 1.0234 | 1.2312 |
| Saturated vapor entropy | kJ/(kg·K) | 1.5987 | 1.6092 |
| Saturated vapor specific volume | m³/kg | 0.048235 | 0.01318 |

### B1. State 1: Compressor Inlet

The refrigerant enters the compressor as saturated vapor
at 5°C. Therefore, its properties correspond to the
saturated vapor values at the evaporator temperature.


h_1=h_g=366.52 kJ/kg

s_1=s_g=1.598 kJ/(kg K)

v_1=v_g=0.048235 m^3/kg

x_1=1

### B2. State 3: Condenser Outlet

The refrigerant exits the condenser as saturated liquid
at 50°C. Therefore, the enthalpy is equal to the saturated
liquid enthalpy at the condenser temperature.


h_3=h_f=269.85 kJ/kg

x_3=0

### B3. State 4: Expansion Valve Outlet

The expansion valve is assumed to operate isenthalpically.
Consequently, the enthalpy remains constant as the
refrigerant passes through the valve.

h_4=h_3=269.85 kJ/kg

The refrigerant quality at the evaporator pressure is
determined using the saturated mixture relationship.

x_4=(h_4-h_f)/(h_g-h_f)

Using the saturation properties at 5°C:

x_4=(269.85-206.51)/(366.52-206.51)

x_4=0.39585

Approximately 39.58% of the refrigerant mass is vapor
following the expansion process, while the remaining
60.42% is liquid.

### B4. State 2s: Isentropic Compressor Outlet

For ideal isentropic compression, the entropy remains
constant between the compressor inlet and outlet.

s_{2s}=s_1=1.5987 kJ/(kg K)

At the condenser temperature of 50°C:

s_f=1.2312 kJ/(kg K)

s_g=1.6092 kJ/(kg K)

Since the isentropic discharge entropy lies between the
saturated liquid and saturated vapor entropy values,
State 2s is located inside the saturation dome.

The quality is calculated as follows:

x_{2s}=(s_{2s}-s_f)/(s_g-s_f)

x_{2s}=(1.5987-1.2312)/(1.6092-1.2312)

x_{2s}=0.97222

The isentropic discharge enthalpy is then determined using
the saturated mixture enthalpy relationship.

h_{2s}=h_f+x_{2s}(h_g-h_f)

h_{2s}=269.85+0.97222(391.98-269.85)

h_{2s}=388.59 kJ/kg

### B5. State 2: Actual Compressor Outlet

The actual compressor discharge enthalpy is calculated
using the specified compressor isentropic efficiency.

eta_c=(h_{2s}-h_1)/(h_2-h_1)

Rearranging for the actual discharge enthalpy:

h_2=h_1+(h_{2s}-h_1)/(eta_c)

h_2=366.52+(388.5875-366.52)/(0.75)

h_2=395.94 kJ/kg

The actual discharge enthalpy exceeds the saturated vapor
enthalpy of 391.98 kJ/kg at the condenser pressure.
Therefore, the actual compressor outlet is in the
superheated vapor region.

### Actual Compressor Discharge Temperature

The actual discharge temperature can be estimated using
the superheated vapor property table.

The following enthalpy values are obtained from the
13 bar and 14 bar pressure tables.

| Pressure (bar) | Temperature (°C) | Enthalpy (kJ/kg) |
|---:|---:|---:|
| 13 | 50 | 392.00 |
| 13 | 55 | 398.30 |
| 14 | 55 | 395.80 |
| 14 | 60 | 402.20 |

First, interpolate at 13 bar:

T_{2,13}=50+
(395.9433-392.00)/(398.30-392.00)(55-50)

T_{2,13}=53.13 degree C

Next, interpolate at 14 bar:

T_{2,14}=55+
(395.9433-395.80)/(402.20-395.80)(60-55)

T_{2,14}=55.11 degrees C

Finally, interpolate between the two pressures:

T_2=53.13+
(13.023-13)/(14-13)(55.11-53.13)

T_2= 53.18 degrees C

The actual compressor discharge temperature is
approximately 53.18°C.

### Completed Thermodynamic State Table

| State | Pressure (bar) | Temperature (°C) | Enthalpy (kJ/kg) | Quality | Phase |
|---|---:|---:|---:|---:|---|
| 1 | 3.731 | 5.00 | 366.52 | 1.000 | Saturated vapor |
| 2s | 13.023 | 50.00 | 388.59 | 0.9722 | Saturated mixture |
| 2 | 13.023 | 53.18 | 395.94 | N/A | Superheated vapor |
| 3 | 13.023 | 50.00 | 269.85 | 0.000 | Saturated liquid |
| 4 | 3.731 | 5.00 | 269.85 | 0.3959 | Saturated mixture |

Additional required state properties:

| Property | Value |
|---|---:|
| State 1 entropy | 1.5987 kJ/(kg·K) |
| State 1 specific volume | 0.048235 m³/kg |
| State 2s entropy | 1.5987 kJ/(kg·K) |

## Part C: System Performance

The thermodynamic state properties determined in Part B
are used to calculate the performance characteristics of
the redesigned automobile air-conditioning system using
R-1234yf refrigerant.

### C1. Refrigeration Effect

The refrigeration effect represents the amount of thermal
energy absorbed by each kilogram of refrigerant as it
passes through the evaporator.

**Equation:**

q<sub>e</sub> = h₁ − h₄

**Calculation:**

q<sub>e</sub> = 366.52 − 269.85

**q<sub>e</sub> = 96.67 kJ/kg**

The R-1234yf refrigeration effect is 96.67 kJ/kg.
This represents the amount of thermal energy absorbed
from the vehicle interior per kilogram of refrigerant.

### C2. Refrigerant Mass Flow Rate

The required refrigerant mass flow rate is determined
using the specified evaporator cooling capacity of 6.50 kW
and the refrigeration effect calculated in Part C1.

**Equation:**

Q̇<sub>e</sub> = ṁ × q<sub>e</sub>

Rearranging to solve for mass flow rate:

ṁ = Q̇<sub>e</sub> / q<sub>e</sub>

**Calculation:**

ṁ = 6.50 / 96.67

**ṁ = 0.06724 kg/s**

A refrigerant mass flow rate of approximately 0.06724 kg/s
is required to maintain the specified cooling capacity
of 6.50 kW.

### C3. Compressor Power

The compressor power requirement is determined using the
refrigerant mass flow rate and the enthalpy increase
across the compressor.

**Equation:**

Ẇ<sub>c</sub> = ṁ × (h₂ − h₁)

**Calculation:**

Ẇ<sub>c</sub> = 0.067239 × (395.9433 − 366.52)

Ẇ<sub>c</sub> = 0.067239 × 29.4233

**Ẇ<sub>c</sub> = 1.9784 kW**

The compressor requires approximately 1.98 kW of
mechanical power to maintain the specified operating
conditions and cooling capacity.

### C4. Cooling Coefficient of Performance

The cooling coefficient of performance (COP) represents
the ratio of the useful cooling capacity to the
compressor power input. A higher COP indicates a more
energy-efficient refrigeration system.

**Equation:**

COP<sub>R</sub> = Q̇<sub>e</sub> / Ẇ<sub>c</sub>

**Calculation:**

COP<sub>R</sub> = 6.50 / 1.9784

**COP<sub>R</sub> = 3.2855**

The redesigned system has a cooling coefficient of
performance of approximately 3.29. This means that the
system provides approximately 3.29 units of cooling
energy for every unit of mechanical energy supplied
to the compressor.

### C5. Condenser Heat Rejection

Applying conservation of energy to the refrigeration cycle,
the condenser must reject both the thermal energy absorbed
by the evaporator and the mechanical energy supplied
by the compressor.

**Equation:**

Q̇<sub>c</sub> = Q̇<sub>e</sub> + Ẇ<sub>c</sub>

**Calculation:**

Q̇<sub>c</sub> = 6.50 + 1.9784

**Q̇<sub>c</sub> = 8.4784 kW**

The condenser must reject approximately 8.48 kW of
thermal energy to the surrounding environment.

#### Verification Using Enthalpy

The condenser heat rejection can also be calculated using
the refrigerant mass flow rate and the enthalpy decrease
across the condenser.

**Equation:**

Q̇<sub>c</sub> = ṁ × (h₂ − h₃)

**Calculation:**

Q̇<sub>c</sub> = 0.067239 × (395.9433 − 269.85)

Q̇<sub>c</sub> = 0.067239 × 126.0933

**Q̇<sub>c</sub> ≈ 8.4784 kW**

Both calculation methods produce approximately the same
result within rounding, confirming that conservation of
energy is satisfied throughout the refrigeration cycle.

### C6. Compressor Inlet Volumetric Flow Rate

The volumetric flow rate entering the compressor is
determined using the refrigerant mass flow rate and
the specific volume at State 1.

**Equation:**

V̇₁ = ṁ × v₁

Where:

- V̇₁ = Compressor inlet volumetric flow rate (m³/s)
- ṁ = Refrigerant mass flow rate (kg/s)
- v₁ = Specific volume at the compressor inlet (m³/kg)

**Calculation:**

V̇₁ = 0.067239 × 0.048235

**V̇₁ ≈ 0.0032433 m³/s**

Converting from cubic meters per second to cubic meters
per hour:

V̇₁ = 0.0032433 × 3600

**V̇₁ = 11.676 m³/h**

The compressor must accommodate an inlet volumetric
flow rate of approximately 11.68 m³/h to maintain the
specified cooling capacity.

This value will be used in Part D to determine the
required change in compressor displacement when
transitioning from R-134a to R-1234yf.

### System Performance Summary

The calculated performance characteristics of the
R-1234yf automobile air-conditioning system are
summarized in the following table.

| Performance Parameter | Symbol | Calculated Value | Units |
|---|---|---:|---|
| Cooling capacity | Q̇<sub>e</sub> | 6.50 | kW |
| Refrigeration effect | q<sub>e</sub> | 96.67 | kJ/kg |
| Refrigerant mass flow rate | ṁ | 0.06724 | kg/s |
| Compressor power | Ẇ<sub>c</sub> | 1.9784 | kW |
| Cooling coefficient of performance | COP<sub>R</sub> | 3.2855 | Dimensionless |
| Condenser heat rejection | Q̇<sub>c</sub> | 8.4784 | kW |
| Compressor inlet volumetric flow | V̇₁ | 0.0032433 | m³/s |
| Compressor inlet volumetric flow | V̇₁ | 11.676 | m³/h |

The results demonstrate that the R-1234yf refrigeration
system can theoretically maintain the required cooling
capacity of 6.50 kW under the specified operating
conditions.

However, differences in the thermodynamic properties
of R-1234yf and R-134a affect the required refrigerant
mass flow rate, compressor power, volumetric flow rate,
and overall energy efficiency.

These performance characteristics are compared with
the original R-134a system in Part D to determine the
necessary engineering design modifications.bundle exec jekyll serve

## Part D: Engineering Evaluation

The performance characteristics of the R-1234yf system
are compared with the R-134a baseline provided in the
assignment.

The percentage change for each performance characteristic
is determined using the following equation:

**% Change = [(New − Original) / Original] × 100**

### Performance Comparison

| Performance Parameter | R-134a | R-1234yf | Percent Change |
|---|---:|---:|---:|
| Cooling capacity (kW) | 6.50 | 6.50 | 0.00% |
| Evaporator pressure (bar) | 3.626 | 3.731 | +2.89% |
| Condenser pressure (bar) | 13.189 | 13.023 | −1.26% |
| Compressor pressure ratio | 3.64 | 3.491 | −4.09% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.18% |
| Refrigerant mass flow (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Discharge enthalpy (kJ/kg) | 286.22 | 395.94 | N/A |
| Compressor power (kW) | 1.79 | 1.9784 | +10.53% |
| Cooling COP | 3.63 | 3.2855 | −9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.4784 | +2.27% |
| Compressor inlet flow (m³/h) | 10.19 | 11.676 | +14.58% |

Absolute discharge enthalpies are included for completeness.
A percentage comparison is not reported because absolute
enthalpies may depend on the property reference states.
Enthalpy differences are more useful for evaluating
thermodynamic performance.

### D1. Change in Refrigerant Mass Flow Rate

**Equation:**

% Change in ṁ = [(ṁ<sub>new</sub> − ṁ<sub>original</sub>) / ṁ<sub>original</sub>] × 100

**Calculation:**

% Change in ṁ = [(0.06724 − 0.05031) / 0.05031] × 100

**% Change in ṁ = +33.65%**

The required refrigerant mass flow rate increases by
approximately 33.65%. This increase is primarily caused
by the lower refrigeration effect of R-1234yf.

### D2. Change in Compressor Inlet Volumetric Flow Rate

**Equation:**

% Change in V̇<sub>1</sub> = [(V̇<sub>new</sub> − V̇<sub>original</sub>) / V̇<sub>original</sub>] × 100

**Calculation:**

% Change in V̇<sub>1</sub> = [(11.676 − 10.19) / 10.19] × 100

**% Change in V̇<sub>1</sub> = +14.58%**

The compressor inlet volumetric flow rate increases by
approximately 14.58%.

### D3. Required Compressor Displacement

The relationship between compressor displacement and
volumetric flow rate is expressed as:

**V̇<sub>1</sub> = η<sub>v</sub> × V<sub>d</sub> × N**

Where:

- V̇<sub>1</sub> = Compressor inlet volumetric flow rate
- η<sub>v</sub> = Volumetric efficiency
- V<sub>d</sub> = Compressor displacement
- N = Compressor rotational speed

Assuming compressor speed and volumetric efficiency
remain constant:

V<sub>d,yf</sub> / V<sub>d,134a</sub> = V̇<sub>1,yf</sub> / V̇<sub>1,134a</sub>

**Calculation:**

V<sub>d,yf</sub> / V<sub>d,134a</sub> = 11.676 / 10.19

V<sub>d,yf</sub> / V<sub>d,134a</sub> = 1.1458

% Change in V<sub>d</sub> = (1.1458 − 1) × 100

**% Change in V<sub>d</sub> = +14.58%**

The compressor displacement must increase by approximately
14.58% to maintain the original cooling capacity under
the specified assumptions.

### D4. Change in Compressor Power

**Equation:**

% Change in Ẇ<sub>c</sub> = [(Ẇ<sub>new</sub> − Ẇ<sub>original</sub>) / Ẇ<sub>original</sub>] × 100

**Calculation:**

% Change in Ẇ<sub>c</sub> = [(1.9784 − 1.79) / 1.79] × 100

**% Change in Ẇ<sub>c</sub> = +10.53%**

The redesigned system requires approximately 10.53%
more compressor power to maintain the same cooling
capacity.

### D5. Change in Cooling COP

**Equation:**

% Change in COP<sub>R</sub> = [(COP<sub>new</sub> − COP<sub>original</sub>) / COP<sub>original</sub>] × 100

**Calculation:**

% Change in COP<sub>R</sub> = [(3.2855 − 3.63) / 3.63] × 100

**% Change in COP<sub>R</sub> = −9.49%**

The coefficient of performance decreases by approximately
9.49%, indicating that the R-1234yf system requires more
energy to provide the same cooling capacity.

### D6. Change in Condenser Heat Rejection

**Equation:**

% Change in Q̇<sub>c</sub> = [(Q̇<sub>new</sub> − Q̇<sub>original</sub>) / Q̇<sub>original</sub>] × 100

**Calculation:**

% Change in Q̇<sub>c</sub> = [(8.4784 − 8.29) / 8.29] × 100

**% Change in Q̇<sub>c</sub> = +2.27%**

The condenser heat-rejection requirement increases by
approximately 2.27%. This increase results from the
additional compressor power required by the redesigned
system.

### D7. Changes in Operating Pressures

#### Evaporator Pressure

The change in evaporator pressure is calculated using:

ΔP<sub>e</sub> = P<sub>e,yf</sub> − P<sub>e,134a</sub>

ΔP<sub>e</sub> = 3.73075 − 3.626

**ΔP<sub>e</sub> = +0.10475 bar**

The percentage change is:

% Change in P<sub>e</sub> = [(3.73075 − 3.626) / 3.626] × 100

**% Change in P<sub>e</sub> = +2.89%**

#### Condenser Pressure

The change in condenser pressure is calculated using:

ΔP<sub>c</sub> = P<sub>c,yf</sub> − P<sub>c,134a</sub>

ΔP<sub>c</sub> = 13.023 − 13.189

**ΔP<sub>c</sub> = −0.166 bar**

The percentage change is:

% Change in P<sub>c</sub> = [(13.023 − 13.189) / 13.189] × 100

**% Change in P<sub>c</sub> = −1.26%**

Although the evaporator and condenser temperatures remain
unchanged, the operating pressures differ because the two
refrigerants have different thermodynamic properties.

### D8. Engineering Discussion

The thermodynamic analysis demonstrates that transitioning
from R-134a to R-1234yf requires several engineering
considerations to maintain the original cooling capacity
of 6.50 kW.

#### Compressor Design

Although the compressor pressure ratio decreases by
approximately 4.09%, the refrigeration effect decreases
by 25.18%. Consequently, a greater refrigerant mass flow
rate is required to absorb the same amount of thermal
energy from the vehicle interior.

The increased mass flow rate results in a 14.58% increase
in compressor inlet volumetric flow. Assuming constant
compressor speed and volumetric efficiency, a compressor
with approximately 14.58% greater displacement would be
required to maintain the specified cooling capacity.

#### Expansion Valve Design

The expansion valve must accommodate the 33.65% increase
in refrigerant mass flow rate while operating under
different pressure conditions.

As a result, the expansion valve may require changes to
its sizing or calibration to ensure that the appropriate
quantity of refrigerant enters the evaporator. The
required modification cannot be determined solely from
the thermodynamic cycle analysis and would require
additional component-specific information.

#### Condenser Performance

The condenser must reject approximately 2.27% more
thermal energy than the original R-134a system.

Although this increase is relatively small, the existing
condenser should be evaluated to determine whether it
can accommodate the additional heat-rejection requirement
while maintaining the specified condenser temperature.

#### Energy Efficiency and Environmental Considerations

The R-1234yf system requires approximately 10.53% more
compressor power and experiences a 9.49% decrease in its
cooling coefficient of performance.

Although R-1234yf provides environmental benefits through
its lower global warming potential, the additional energy
required to operate the system demonstrates the importance
of considering both direct refrigerant emissions and
indirect emissions associated with energy consumption.

A complete environmental assessment would require
additional information regarding refrigerant leakage,
vehicle energy consumption, operating conditions, and
the expected service life of the system.


## Conclusion

This project applied the principles of thermodynamics
to evaluate the conversion of an automobile
air-conditioning system from R-134a to R-1234yf.

Using refrigerant property tables, conservation of energy,
and compressor efficiency relationships, the operating
conditions and performance characteristics of the
redesigned system were determined.

