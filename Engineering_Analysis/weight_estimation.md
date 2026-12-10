# UAV Weight Estimation – DBAAS

## 1. Purpose
This document records the current mass baseline and preliminary weight-related calculations for the Drone-Based Arrhythmia Assessment System (DBAAS).

## 2. Current design inputs

| Parameter | Current value |
|---|---:|
| UAV mass, including battery and excluding payload | 4.0 kg |
| Medical payload mass | 2.0 kg |
| Number of motors | 4 |
| Frame configuration | X-frame quadrotor |
| Propeller diameter | 18 in |
| Battery | 6S LiPo, 8000 mAh |
| Flight controller | MicoAir 743 V2 |

The 4.0 kg UAV mass is treated as including the installed battery. The battery mass must not be added again to the take-off mass.

## 3. Maximum take-off mass

\[
m_{MTOW}=m_{UAV}+m_{payload}=4.0+2.0=\boxed{6.0\;kg}
\]

Using standard gravitational acceleration, \(g=9.81\;m/s^2\):

\[
W=m_{MTOW}g=6.0(9.81)=\boxed{58.86\;N}
\]

## 4. Payload fraction

\[
\text{Payload fraction}=\frac{2.0}{6.0}\times100=\boxed{33.33\%}
\]

## 5. Ideal hover thrust per motor

For a four-motor aircraft in steady, symmetric hover, assuming equal thrust sharing:

\[
T_{motor} = \frac{58.86}{4}=14.715\;N
\]

This is approximately 1.50 kgf per motor.

## 6. Design notes and limitations

- The 4.0 kg UAV mass is the implied non-payload mass consistent with the user-confirmed 6.0 kg MTOW and 2.0 kg payload.
- Confirm this value using a component-level mass breakdown and physical weighing.
- Check the loaded centre of gravity and motor-to-motor mass symmetry.
- Verify frame, arm, landing gear and payload-mount structural margins.
- Recalculate mass properties whenever hardware changes.

## 7. Status

The 6.0 kg MTOW is the current project design value. The implied 4.0 kg UAV mass should be checked against the measured, fully configured aircraft mass.
