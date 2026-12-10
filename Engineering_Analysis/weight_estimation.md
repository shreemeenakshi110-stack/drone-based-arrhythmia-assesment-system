# UAV Weight Estimation – DBAAS

## 1. Purpose
This document records the current mass baseline and preliminary weight-related calculations for the Drone-Based Arrhythmia Assessment System (DBAAS).

## 2. Current design inputs

| Parameter | Current value |
|---|---:|
| Configured UAV mass, including battery | 4.5 kg |
| Medical payload mass | 2.0 kg |
| Number of motors | 4 |
| Frame configuration | X-frame quadrotor |
| Propeller diameter | 18 in |
| Battery | 6S LiPo, 8000 mAh |
| Flight controller | MicoAir 743 V2 |

The 4.5 kg aircraft mass is reported to include the battery. The battery mass must not be added again to the take-off mass.

## 3. Maximum take-off mass

\[
m_{MTOW}=m_{UAV}+m_{payload}
\]

\[
m_{MTOW}=4.5+2.0=\boxed{6.5\;kg}
\]

Using standard gravitational acceleration, \(g=9.81\;m/s^2\):

\[
W=m_{MTOW}g=6.5(9.81)=\boxed{63.765\;N}
\]

## 4. Payload fraction

\[
\text{Payload fraction}=\frac{m_{payload}}{m_{MTOW}}\times100
=\frac{2.0}{6.5}\times100
=\boxed{30.77\%}
\]

## 5. Ideal hover thrust per motor

For a four-motor aircraft in steady, symmetric hover, assuming equal thrust sharing:

\[
T_{motor}=\frac{W}{4}=\frac{63.765}{4}
=15.94\;N
\]

This is approximately 1.625 kgf per motor.

## 6. Illustrative thrust-to-weight target

If a 2:1 maximum thrust-to-weight ratio is adopted as a preliminary design target:

\[
T_{total,max}=2W=127.53\;N
\]

\[
T_{motor,max}=\frac{127.53}{4}=31.88\;N
\]

This corresponds to approximately 3.25 kgf per motor. It is a target for component evaluation, not a measured or confirmed capability of the selected propulsion system.

## 7. Design notes and limitations

- Confirm that the stated 4.5 kg mass includes every installed component other than the 2 kg payload.
- Record the measured mass breakdown when available.
- Check the loaded centre of gravity and motor-to-motor mass symmetry.
- Verify frame, arm, landing gear and payload-mount structural margins.
- Recalculate the mass properties whenever hardware changes.

## 8. Status

The 6.5 kg MTOW is calculated from the currently supplied mass values. It remains a design baseline pending a documented component-level mass breakdown and physical weighing of the fully configured aircraft.
