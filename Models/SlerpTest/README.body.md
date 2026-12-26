## Reading the dials

View the dials from the positive Z axis and play the four-second animation. Each orange hand rotates about its pivot. The cyan ring follows a separate translation track. The orange tip should stay inside the ring.

The hands move out for two seconds and return for two seconds. Pause at one second to check the top row. The first two hands should both point to 10 o'clock. The next two should point to 9 and 3 o'clock, respectively. Checking only the endpoints would miss a hand that took the wrong path.

Also check the half-turns at 0.5 seconds. Each hand should be 45° from vertical. A player that always interpolates quaternion components linearly and normalizes the result reaches only about 36.87° here, even though it agrees at one second.

## Rotation cases

Each label describes the dot product of adjacent rotation keys, before any sign change or clamping. The values below use the stored float32 components and double-precision arithmetic.

| Dial | Dot product | Expected behavior on the outward leg |
| --- | ---: | --- |
| `+0.5` | 0.5 | Turn 120° counterclockwise. |
| `-0.5` | −0.5 | Negate the second quaternion and follow the same short arc as the first hand. |
| `0+` | 0 | Keep the positive Z component of the second quaternion and turn 180° counterclockwise. |
| `0-` | 0 | Keep the negative Z component and turn 180° clockwise. |
| `~+1` | 0.999999126 | Turn 0.15° counterclockwise. |
| `~-1` | −0.999999126 | Correct the sign before interpolating the same small turn. |
| `>1` | 1.000000054 | Handle the rounding overshoot and turn about 0.01146° counterclockwise. |
| `<-1` | −1.000000054 | Correct the sign and handle the same overshoot. |

The two zero labels distinguish the signs of the **Z components**, not two different dot products. Negating the second quaternion at zero reverses the half-turn.

The bottom row should look nearly stationary. Inspect the interpolated quaternions for finite components and unit length. With a threshold of 10⁻⁶, both near-one cases exercise linear interpolation followed by normalization. The threshold is implementation-defined. At the midpoint, omitting normalization in these two cases gives a length error of about 2.23 × 10⁻⁷ in double precision.

The last two cases use distinct, nearly parallel rotations. Floating-point rounding can put the absolute dot product above one. The exact result depends on arithmetic precision and whether the inputs were normalized again. Clamp the sign-corrected dot product before evaluating the inverse cosine.

## Reference motion

Each hand uses three `LINEAR` rotation keys at 0, 2 and 4 seconds. Each ring uses 121 `LINEAR` translation keys sampled at 30 Hz from the intended angle. For an angle θ measured counterclockwise from 12 o'clock, the ring center in the dial's XY plane is `0.565 × (−sin θ, cos θ)` meters.

Between samples the ring follows a chord. On the half-turns the maximum distance from the circular arc is about 0.194 mm. Compare the projected centers in the XY plane, since the ring and hand sit at different depths.
