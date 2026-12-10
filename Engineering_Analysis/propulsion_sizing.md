# Preliminary Propulsion Sizing – DBAAS

## 1. Purpose
This document establishes first-order propulsion requirements for the current DBAAS quadrotor configuration. It does not claim that a particular motor, ESC or propeller combination has been validated.

## 2. Current configuration

| Parameter | Current value |
|---|---:|
| Aircraft mass including battery | 4.5 kg |
| Payload mass | 2.0 kg |
| Calculated MTOW | 6.5 kg |
| Motor count | 4 |
| Frame | X-frame |
| Propeller diameter | 18 in |
| Battery | 6S LiPo, 8000 mAh |
| Flight controller | MicoAir 743 V2 |

## 3. Hover thrust requirement

The aircraft weight at the calculated 6.5 kg MTOW is:

\[
W=mg=6.5(9.81)=63.765\;N
\]

For ideal symmetric hover with four motors sharing the load equally:

\[
T_{hover,motor}=\frac{63.765}{4}
=15.94\;N
\]

This is approximately 1.625 kgf per motor. Actual motor loading can differ due to centre-of-gravity offset, manoeuvres, aerodynamic interaction and control allocation.

## 4. Illustrative maximum-thrust target

For preliminary screening only, a 2:1 maximum thrust-to-weight target gives:

\[
T_{total,max,target}=2(63.765)=127.53\;N
\]

\[
T_{motor,max,target}=\frac{127.53}{4}
=31.88\;N\approx3.25\;kgf
\]

This target must be checked against measured or manufacturer-published thrust data for the exact motor, propeller and battery voltage combination. It is not evidence that the current system achieves this ratio.

## 5. Battery nominal energy

For a 6S LiPo battery, using 3.7 V nominal voltage per cell:

\[
V_{nom}=6(3.7)=22.2\;V
\]

Capacity:

\[
C=8000\;mAh=8\;Ah
\]

Nominal energy:

\[
E_{nom}=V_{nom}C=22.2(8)=177.6\;Wh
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

Using aircraft weight force:

\[
DL=\frac{63.765}{0.656}\approx97.2\;N/m^2
\]

This is a geometric first-order estimate; it does not account for rotor interference or installation effects.

## 7. Information required before endurance or compatibility claims

The following data are still required:

- Exact motor manufacturer and model.
- Motor KV rating and manufacturer thrust/current test data.
- Exact propeller model, pitch and blade count.
- ESC model, continuous current rating and cooling conditions.
- Battery C-rating, manufacturer, condition and allowed voltage limits.
- Measured current and voltage during representative hover/thrust tests.
- Actual fully loaded mass and centre-of-gravity location.

## 8. Endurance estimate – not yet established

A defensible endurance estimate cannot be calculated from battery capacity alone. It requires representative electrical power/current measurements and a defined usable battery energy limit. Do not treat nominal energy divided by an assumed power as a validated flight-time result.

## 9. Safety and validation

Before flight, verify propeller-motor compatibility, ESC current margin, wiring and connector ratings, battery discharge capability, frame clearance, vibration, failsafe configuration and controlled thrust-test results. Conduct testing in a suitable controlled area with appropriate safety precautions.

## 10. Status

This is a preliminary analytical sizing note based on the currently supplied configuration. Propulsion component compatibility, maximum thrust, electrical loading and endurance remain unverified.
