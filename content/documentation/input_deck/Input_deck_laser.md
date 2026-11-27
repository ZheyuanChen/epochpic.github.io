---
draft: false
toc: true
type: docs

title: Laser block
linktitle: Laser block
weight: 120
menu:
  documentation:
    parent: Input deck
    weight: 10
---

This block contains information about laser boundary sources. See [EPOCH
input deck][Input_deck] for more information on the
input deck.

Laser blocks attach an EM wave source to a boundary which is set as
**simple_laser**.

```perl
begin:laser
   boundary = x_min
   id = 1
   intensity_w_cm2 = 1.0e15
   lambda = 1.06 * micron
   pol_angle = 0.0
   phase = 0.0
   t_profile = gauss(time, 40.0e-15, 40.0e-15)
   t_start = 0.0
   t_end = 80.0e-15
end:laser
```

As already mentioned in the discussion of laser boundaries in the
[boundaries][Input_deck_boundaries] block, lasers are
attached to compatible boundaries here in the initial conditions deck.
- `boundary` - The boundary on which to attach the laser. In
1D, the directions can be either x_min or x_max. "left" and "right"
are accepted as a synonyms. In 2D, y_min and y_max may also be
specified. These have synonyms of "down" and "up". Finally, 3D adds
z_min and z_max with synonyms of "back" and "front".
- `amp` - The amplitude of the $E$ field of the laser in
$V/m$.
- `intensity` - The intensity of the laser in $W/m^2$. There
is no need to specify both intensity and amp and the last specified in
the block is the value used. It is mandatory to specify at least one.
The amplitude of the laser is calculated from intensity using the
formula `amp = sqrt(2*intensity/c/epsilon0)`. "irradiance" is accepted
as a synonym. Note that spatial and temporal profiles are applied to
the electromagnetic fields of the laser, not the intensity. For 
example, if a laser enters through a boundary in a cell where the 
profile is set to 0.5, the intensity would be reduced to 0.25 the value
set here.
- `intensity_w_cm2` - This is identical to the
**intensity** parameter described above, except that the units are
specified in $W/cm^2$.
- `id` - An id code for the laser. Used if you specify the
laser time profile in the EPOCH source rather than in the input deck.
Does not have to be unique, but all lasers with the same id will have
the same time profile. This parameter is optional and is not used under
normal conditions.
- `omega` - Angular frequency (rad/s not Hz) for the laser.
- `frequency` - Ordinary frequency (Hz not rad/s) for the
laser.
- `lambda` - Wavelength in a vacuum for the laser specified
in $m$. If you want to specify in $\mu m$ then you can multiply by the
constant "micron". One of **lambda** or **omega** (or **frequency**) is
a required parameter.
- `pol_angle` - Polarisation angle for the electric field of
the laser in radians. This parameter is optional and has a value of zero
by default. The angle is measured with respect to the right-hand triad
of propagation direction, electric and magnetic fields. Although the 1D
code has no $y$ or $z$ spatial axis, the fields still have $y$ and $z$
components. If the laser is on **x_min** then the default $E$ field is
in the $y$-direction and the $B$ field is the $z$-direction. The
polarisation angle is measured clockwise about the $x$-axis with zero
along the $E_y$ direction. If the laser is on **x_max** then the angle
is anti-clockwise.
\*\*Similarly, for propagation directions:
\*\**y_min* - angle about $y$-axis, zero along $z$-axis
\*\**z_min* - angle about $z$-axis, zero along $x$-axis
\*\**y_max* - angle anti-clockwise about $y$-axis, zero along $z$-axis
\*\**z_max* - angle anti-clockwise about $z$-axis, zero along $x$-axis
- `pol` - This is identical to *pol_angle* with the angle
specified in degrees rather than radians. If both are specified then the
last one is used.
- `phase` - The phase profile of the laser wavefront given in
radians. Phase may be a function of both space and time. The laser is
driven using ${\rm{sin}}(\omega t + \phi)$ and **phase** is the $\phi$
parameter. There is zero phase shift applied by default.
- `profile` - The spatial profile of the laser. This should
be a spatial function not including any values in the direction normal
to the boundary on which the laser is attached, and the expression will
be evaluated at the boundary. It may also be time-dependant. The laser
field is multiplied by the profile to give its final amplitude so the
intention is to use a value between zero and one. By default it is a
unit constant and therefore has no affect on the laser amplitude. This
parameter is redundant in 1D and is only included for consistency with
2D and 3D versions of the code. 
- `t_profile` - Used to specify the time profile for the
laser amplitude. Like **profile** the laser field is multiplied by this
parameter but it is only a function of time and not space. In a similar
manner to **profile**, it is best to use a value between zero and one.
Setting values greater than one is possible but will cause the maximum
laser intensity to grow beyond **amp**. In previous versions of EPOCH,
the **profile** parameter was only a function of space and this
parameter was used to impose time-dependance. Since **profile** can now
vary in time, **t_profile** is no longer needed but it has been kept to
facilitate backwards compatibility. It can also make input decks clearer
if the time dependance is given separately. The default value of
**t_profile** is just the real constant value of 1.0.
- `t_start` - Start time for the laser in seconds. Can be
set to the string "start" to start at the beginning of the simulation.
This is the default value. When using this parameter, the laser start is
hard. To get a soft start use the **t_profile** parameter to ramp the
laser up to full strength.
- `t_end` - End time for the laser in seconds, can be set to
the string "end" to end at the end of the simulation. This is the
default value. When using this parameter, the laser end is clipped
straight to zero at $t > t_end$. To get a soft end use the
**t_profile** parameter to ramp the laser down to zero.
- `use_custom_profile` - Read the laser amplitude and, optionally, its
phase from files instead of the analytic expressions (`epoch2d` and
`epoch3d` only). See [below](#custom_profiles).
If you add multiple laser blocks to the initial conditions file then the
multiple lasers will be additively combined on the boundary.

In theory, any laser time profile required is possible, but the core
FDTD solver for the EM fields in EPOCH produces spurious results if
sudden changes in the field intensity occur. This is shown below. The
pulse shown on the left used a constant *t_profile* and used *t_end*
to stop the laser after 8fs. Since the stopping time was not an exact
multiple of the period, the result was to introduce spurious
oscillations behind the pulse. If the laser had a finite phase shift so
that the amplitude did not start at zero, a similar effect would be
observed on the front of the pulse.

![A laser pulse with a sharp cutoff shows numerical artefacts behind the
pulse.
](Pulse2.png)

![A laser pulse with a smooth temporal profile shows no
artefacts.](Pulse1.png)

The second figure instead used a Gaussian window function with a
characteristic width of 8fs as well as using *t_end* to introduce a
hard cutoff. It can clearly be seen that there are no spurious
oscillations and the wave packet propagates correctly, showing only some
dispersive features.

There is no hard and fast rule as to how rapid the rise or fall for a
laser can be, and the best advice is to simply test the problem and see
whether any problems occur. If they do then there are various solutions.
Essentially, the timestep must be reduced to the point where the sharp
change in amplitude can be accommodated. The best solution for this is
to increase the spatial resolution (with a comparable increase in the
number of pseudoparticles), thus causing the timestep to drop via the
CFL condition.

This is computationally expensive, and so a cheaper option is simply to
decrease the input.deck option *dt_multiplier*. This artificially
decreases the timestep below the timestep calculated from the internal
stability criteria and allows the resolution of sharp temporal
gradients. This is an inferior solution since the FDTD scheme has
increased error as the timestep is reduced from that for EM waves. EPOCH
includes a high order field solver to attempt to reduce this.



# Custom profiles from files {#custom_profiles}

In `epoch2d` and `epoch3d`, the amplitude and phase of a laser can be read
from data files instead of the analytic `profile`, `t_profile` and `phase`
expressions. The injected field is

$$
E = E_0 A \sin(\omega t + \varphi),
$$

where $E_0$ is the peak field set by `amp` or `intensity_w_cm2`, and the
amplitude $A$ and phase $\varphi$ are arbitrary functions of the
transverse coordinates on the boundary and, optionally, of time. This is
useful for profiles that cannot be written as one of EPOCH's analytic
functions, and for driving EPOCH with the output of a laser propagation
code such as [LASY](https://github.com/LASY-org/lasy). `epoch1d` does
not support custom profiles.

Each laser block uses one of two modes:

- **Spatiotemporal** (`use_spatiotemporal_profile = T`). The amplitude
  $A(\mathrm{transverse}, t)$ is read from file and interpolated onto the
  boundary at every time step: $A(y, t)$ in 2D and
  $A(\mathrm{tr1}, \mathrm{tr2}, t)$ in 3D.
- **Static spatial** (`use_spatiotemporal_profile = F`). A
  time-independent amplitude $A(\mathrm{transverse})$ is read from file
  and interpolated onto the boundary once at start-up; the temporal
  envelope is set in the deck with `t_profile`.

In both modes the phase can also be read from file, on the same grid as
the amplitude.

## 2D parameters {#custom_profiles_2d}

```perl
begin:laser
   boundary = x_min
   intensity_w_cm2 = 1.0e22
   lambda = 1.0 * micron
   pol = 0

   use_custom_profile = T
   use_spatiotemporal_profile = T
   profile_data_file = amplitude.dat

   n_t = 50
   n_y = 30
   y_min = -10.0 * micron
   y_max = 10.0 * micron
   t_start = 0
   t_end = 30 * femto

   use_phase_from_file = T
   phase_data_file = phase.dat
end:laser
```

- `use_custom_profile` - Logical flag which turns on custom profiles. It
must be "T" for any of the parameters below to take effect. The default
is "F", which leaves the standard laser behaviour unchanged.

- `use_spatiotemporal_profile` - Logical flag which selects the mode. If
"T", the amplitude $A(y, t)$ is read and interpolated at every time step.
If "F", a static profile $A(y)$ is read and interpolated once at start-up,
and the temporal envelope comes from `t_profile`. The default is "T" in
`epoch2d` and "F" in `epoch3d`, so it is best to set it explicitly.

- `profile_data_file` - Path to the amplitude file. Relative paths are
taken from the output directory; absolute paths are used as given. The
default is "temporal_spatial_profile.dat" (spatiotemporal) or
"spatial_profile.dat" (static).

- `n_t_points` - Number of time points in the file. Required in the
spatiotemporal mode. "n_t" is accepted as an alias.

- `n_transverse_points` - Number of transverse points in the file (at
least 2). Required in both modes. "n_y" is accepted as an alias.

- `profile_transverse_min`, `profile_transverse_max` - Transverse
bounds of the profile grid, in metres. Required in both modes. "y_min"
and "y_max" are accepted as aliases. For a laser on a $y$ boundary the
transverse axis is $x$, so the `profile_transverse_*` names read better
there.

- `t_start`, `t_end` - The standard laser start and end times also set
the time axis of the profile grid, which runs from `t_start` to `t_end`
with `n_t` uniformly spaced points. The laser is off outside this window.

- `use_phase_from_file` - Logical flag. If "T", the phase is also read
from file: $\varphi(y, t)$ is interpolated at every time step in the
spatiotemporal mode, and $\varphi(y)$ once at start-up in the static
mode. Any `phase` expression in the deck is then ignored. The default is
"F", in which case the phase is set by `phase` as usual.

- `phase_data_file` - Path to the phase file, in radians, resolved in
the same way as `profile_data_file`. It must be on the same grid as the
amplitude file. The default is "phase_profile.dat".

## 3D parameters {#custom_profiles_3d}

In 3D the boundary has two transverse axes, called `tr1` and `tr2`. Their
meaning depends on the boundary the laser is attached to:

| boundary | tr1 axis | tr2 axis |
|----------|----------|----------|
| `x_min`, `x_max` | $y$ | $z$ |
| `y_min`, `y_max` | $x$ | $z$ |
| `z_min`, `z_max` | $x$ | $y$ |

A spatiotemporal laser on `x_min` with amplitude and phase from files,
written with the axis names:

```perl
begin:laser
   boundary = x_min
   intensity_w_cm2 = 1.0e22
   lambda = 1.0 * micron
   pol = 0

   use_custom_profile = T
   use_spatiotemporal_profile = T
   profile_data_file = amplitude.dat

   n_y_points = 48
   n_z_points = 40
   n_t_points = 16
   y_min = -8.0 * micron
   y_max = 8.0 * micron
   z_min = -8.0 * micron
   z_max = 8.0 * micron
   t_start = 0
   t_end = 60 * femto

   use_phase_from_file = T
   phase_data_file = phase.dat
end:laser
```

The same grid with the boundary-independent names, which suit decks
written by tools that do not know the boundary:

```perl
   n_tr1 = 48
   n_tr2 = 40
   n_t = 16
   tr1_min = -8.0 * micron
   tr1_max = 8.0 * micron
   tr2_min = -8.0 * micron
   tr2_max = 8.0 * micron
```

`use_custom_profile`, `use_spatiotemporal_profile`, `profile_data_file`,
`use_phase_from_file`, `phase_data_file`, `t_start` and `t_end` behave as
in 2D. The grid is declared with:

- `n_transverse1_points`, `n_transverse2_points` - Number of points along
tr1 and tr2 (at least 2 each). Required in both modes. "n_tr1" and
"n_tr2" are accepted as aliases.

- `n_t_points` - Number of time points (at least 2). Required in the
spatiotemporal mode and ignored in the static mode. "n_t" is accepted as
an alias.

- `profile_transverse1_min`, `profile_transverse1_max`,
`profile_transverse2_min`, `profile_transverse2_max` - Bounds of the
profile grid along tr1 and tr2, in metres. Required in both modes.
"tr1_min", "tr1_max", "tr2_min" and "tr2_max" are accepted as aliases.

- `n_{x,y,z}_points` (or `n_{x,y,z}`), `{x,y,z}_min`, `{x,y,z}_max` -
Axis-named aliases for the point counts and bounds above, mapped to tr1
or tr2 according to the table. Naming the propagation axis (for example
`n_x_points` for an `x_min` laser) is an error; EPOCH reports the element
and its line.

## File format {#custom_profiles_file_format}

All files are [raw binary][Binary_files] without a header: the shape and
bounds are declared in the deck as above. Each file holds 64-bit IEEE 754
floating-point values in Fortran (column-major) order:

- **2D spatiotemporal** $A(y, t)$: $y$ varies fastest, then time;
  $n_y n_t$ values.
- **2D static** $A(y)$: $n_y$ values.
- **3D spatiotemporal** $A(\mathrm{tr1}, \mathrm{tr2}, t)$: tr1 varies
  fastest, then tr2, then time; $n_{\rm tr1} n_{\rm tr2} n_t$ values.
- **3D static** $A(\mathrm{tr1}, \mathrm{tr2})$: tr1 varies fastest;
  $n_{\rm tr1} n_{\rm tr2}$ values.

EPOCH checks the file size against the declared shape when it loads the
file and stops, giving the expected and actual sizes, if they differ. The
check cannot detect a transposed array of the same size, so the order
above must be respected.

The grids must be uniform: EPOCH rebuilds the axes from the declared
bounds and point counts, like `numpy.linspace`. Amplitudes should be
normalised to $[0, 1]$, since EPOCH multiplies them by the peak field.
Phases are in radians and are used as given, with no offset added.

Interpolation is linear in each axis. In the spatiotemporal mode, points
outside the declared transverse bounds get zero amplitude and phase; in
the static mode they take the value at the nearest edge of the grid. In
both cases the grid should cover the part of the boundary the laser is
meant to illuminate, with some margin.

In NumPy, the Fortran order above is a C-ordered array with the axes
reversed, written with `tofile()`; no transpose is needed:

| file | NumPy shape |
|------|-------------|
| 2D spatiotemporal | `(n_t, n_y)` |
| 2D static | `(n_y,)` |
| 3D spatiotemporal | `(n_t, n_tr2, n_tr1)` |
| 3D static | `(n_tr2, n_tr1)` |

Files for the 2D example above:

```python
import numpy as np

N_T, N_Y = 50, 30
Y_MIN, Y_MAX = -10e-6, 10e-6
T_START, T_END = 0.0, 30e-15

y = np.linspace(Y_MIN, Y_MAX, N_Y)
t = np.linspace(T_START, T_END, N_T)
tg, yg = np.meshgrid(t, y, indexing="ij")  # shape (N_T, N_Y)

t0, tau, w0 = 15e-15, 5e-15, 3e-6
amplitude = np.exp(-(((tg - t0) / tau) ** 2)) * np.exp(-((yg / w0) ** 2))
amplitude.astype(np.float64).tofile("amplitude.dat")

phase = np.zeros((N_T, N_Y))  # flat phase
phase.astype(np.float64).tofile("phase.dat")
```

Files for the 3D example above (an `x_min` laser, so tr1 is $y$ and tr2
is $z$):

```python
import numpy as np

N_Y, N_Z, N_T = 48, 40, 16  # n_tr1, n_tr2, n_t
Y_MIN, Y_MAX = -8e-6, 8e-6
Z_MIN, Z_MAX = -8e-6, 8e-6
T_START, T_END = 0.0, 60e-15

y = np.linspace(Y_MIN, Y_MAX, N_Y)
z = np.linspace(Z_MIN, Z_MAX, N_Z)
t = np.linspace(T_START, T_END, N_T)
tg, zg, yg = np.meshgrid(t, z, y, indexing="ij")  # shape (N_T, N_Z, N_Y)

t0, tau, w0 = 30e-15, 10e-15, 3e-6
amplitude = np.exp(-(((tg - t0) / tau) ** 2)) * np.exp(-(yg**2 + zg**2) / w0**2)
amplitude.astype(np.float64).tofile("amplitude.dat")

phase = np.zeros((N_T, N_Z, N_Y))
phase.astype(np.float64).tofile("phase.dat")
```

## Phase convention {#custom_profiles_phase}

EPOCH adds the carrier phase $\omega t$ itself, so the phase file must
hold only the slowly varying envelope phase $\varphi$, not the carrier.
This is the same in 2D and 3D.

A complex envelope from LASY describes the field
$E = |E| \cos(\omega_0 t - \varphi_{\rm LASY})$. The phase to write for
EPOCH is

$$
\varphi = -(\varphi_{\rm LASY} - \varphi_{\rm ref}) - \varphi_{\rm Gouy},
$$

where $\varphi_{\rm ref}$ is the on-axis phase at the time of peak
intensity and $\varphi_{\rm Gouy}$ is the Gouy phase. Subtracting
$\varphi_{\rm ref}$ removes the arbitrary global phase that the
propagator imprints on the envelope; without it, a comparison with an
analytic laser can be off by a large constant phase. The $\pi/2$ that
converts $\cos$ to $\sin$ is a constant and does not change the shape of
the field; the sign and the reference subtraction are what matter.

## Two polarisation channels {#custom_profiles_two_channels}

One custom-profile laser block drives one transverse field component. To
control both components independently, for example for elliptical or
circular polarisation or any state that is not a single scalar profile,
add a second block on the same boundary with `pol` rotated by 90°. Each
block reads its own files:

```perl
begin:laser
   boundary = x_min
   pol = 0
   profile_data_file = amplitude_h.dat  # drives Ey
   # other parameters as above
end:laser

begin:laser
   boundary = x_min
   pol = 90
   profile_data_file = amplitude_v.dat  # drives Ez
   # other parameters as above
end:laser
```

Each block keeps its own copy of its data, so the two files may differ in
shape and resolution.

## Limitations and memory use {#custom_profiles_limitations}

- `epoch1d` does not support custom profiles.
- All grids must be uniform.
- In 2D, the whole profile array is held by every rank.
- In 3D, each MPI rank holds only the part of a spatiotemporal array
  that covers its own patch of the laser boundary (plus one cell),
  loaded one time slice at a time, so the memory per rank is roughly the
  rank's fraction of the boundary times
  $8 n_{\rm tr1} n_{\rm tr2} n_t$ bytes. The file is read after the
  initial load balance (`use_pre_balance`), and with dynamic load
  balancing (`use_balance = T`) it is read again whenever the domain is
  redistributed.
- In 3D, a laser on a $y$ or $z$ boundary with a moving window keeps the
  whole array on every rank, since the window moves along its tr1 axis
  ($x$).

<!-- ########################  Cross references  ######################## -->


[Input_deck]: /documentation/input_deck/input_deck
[Input_deck_boundaries]: /documentation/input_deck/input_deck_boundaries
[Binary_files]: /documentation/input_deck/binary_files
