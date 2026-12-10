# Preliminary Propulsion Sizing – DBAAS

## 1. Purpose
This document records the current propulsion configuration and first-order thrust calculations for the DBAAS quadrotor. Reported maximum thrust is distinguished from independently validated performance.

## 2. Current configuration

| Parameter | Current value |
|---|---:|
| MTOW | 6.0 kg |
| Payload mass | 2.0 kg |
| Implied UAV mass including battery, excluding payload | 4.0 kg |
| Motor count | 4 |
| Motor specification | 5008, 340 KV |
| ESC | 4-in-1, stated 70 A |
| Flight controller | MicoAir 743 V2 |
| Frame | X-frame |
| Propeller diameter | 18 in |
| Battery | 6S LiPo, 8000 mAh |
| Reported total maximum thrust | 12 kgf |

The motor manufacturer/model and exact ESC model are not yet recorded. The meaning of the 70 A rating (per channel or aggregate, continuous or burst) must be checked against the ESC datasheet.

## 3. Hover thrust requirement

At the 6.0 kg MTOW:

\[
W=mg=6.0(9.81)=58.86\;N
\]

For ideal symmetric hover with four motors sharing the load equally:

\[
T_{hover,motor}=\frac{58.86}{4}=14.715\;N\approx1.50\;kgf
\]

Actual motor loading can differ due to centre-of-gravity offset, manoeuvres, aerodynamic interaction and control allocation.

## 4. Reported maximum thrust and thrust-to-weight ratio

The project currently records a user-reported total maximum thrust of 12 kgf. Assuming equal thrust sharing:

\[
T_{max,motor}=\frac{12}{4}=3.0\;kgf
\]

The corresponding thrust-to-weight ratio is:

\[
T/W=\frac{12\;kgf}{6\;kg}=\boxed{2.0}
\]

This is a calculated ratio based on the reported 12 kgf figure. It is not independently verified test data. Confirm the thrust using manufacturer test data or a controlled thrust stand with the exact motor, 18-inch propeller, 6S battery voltage and ESC setup.

## 5. Battery nominal energy

For a 6S LiPo battery, using 3.7 V nominal voltage per cell:

\[
V_{nom}=6(3.7)=22.2\;V
\]

\[
C=8000\;mAh=8\;Ah
\]

\[
E_{nom}=22.2(8)=177.6\;Wh
\]

This is nominal stored energy. Usable energy is lower and depends on the permitted discharge window, current, temperature, battery condition and voltage sag.

## 6. Propeller geometry

The stated propeller diameter is 18 in:

\[
D=18(25.4)=457.2\;mm
\]

\[
R=228.6\;mm=0.2286\;m
\]

Assuming four non-overlapping rotor disks, the ideal combined disk area is:

\[
A=4\pi R^2=4\pi(0.2286)^2\approx0.656\;m^2
\]

At 6.0 kg MTOW, the corresponding disk loading estimate is:

\[
DL=\frac{58.86}{0.656}\approx89.7\;N/m^2
\]

This is a geometric first-order estimate; it does not account for rotor interference or installation effects.

## 7. Information required for validation

- Exact motor manufacturer and model, plus motor datasheet.
- Manufacturer thrust/current data for the exact 18-inch propeller and 6S voltage.
- Exact propeller model, pitch and blade count.
- Exact 4-in-1 ESC model and clarification of its 70 A rating.
- Battery C-rating, manufacturer, condition and allowed voltage limits.
- Measured current, voltage and thrust during representative tests.
- Actual fully loaded mass and centre-of-gravity location.

## 8. Endurance estimate – not yet established

A defensible endurance estimate cannot be calculated from battery capacity alone. It requires representative electrical power/current measurements and a defined usable battery energy limit.

## 9. Safety and validation

Before flight, verify propeller-motor compatibility, ESC current margin, wiring and connector ratings, battery discharge capability, frame clearance, vibration, failsafe configuration and controlled thrust-test results. Conduct testing in a suitable controlled area with appropriate safety precautions.

## 10. Status

This is a preliminary analytical sizing note based on the currently supplied configuration. The 12 kgf total thrust is recorded as user-reported and remains to be verified. Electrical compatibility and endurance are not yet established.
