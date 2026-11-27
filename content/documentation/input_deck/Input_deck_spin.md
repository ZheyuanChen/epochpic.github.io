---
draft: false
toc: true
type: docs

title: Spin and polarisation
linktitle: Spin and polarisation
weight: 205
menu:
  documentation:
    parent: Input deck
    weight: 10
---

This page describes the spin and polarisation package and the input deck
keys that control it. It extends the [QED block][Input_deck_qed], the
[bremsstrahlung block][Input_deck_bremsstrahlung], the
[species block][Input_deck_species] and the
[output block][Input_deck_output_block]. See [EPOCH input
deck][Input_deck] for more information on the input deck.

With the package compiled in, every macro-particle carries a
three-component vector:

- for electrons, positrons and other charged species, the rest-frame
  **spin** vector;
- for photons, the **Stokes vector** of the polarisation.

On this page "polarisation" refers to photons and "spin" to leptons. The
implementation, its conventions and its validation are described in Chen
_et al._[^1]; the treatment broadly follows Qian.[^2] The package works
in `epoch1d`, `epoch2d` and `epoch3d` with the same deck keys.

# Overview

The package models the following processes:

- **Spin precession.** Spins precess in the electromagnetic fields
  according to the Thomas–Bargmann–Michel–Telegdi (T-BMT) equation. This
  needs no QED. With `use_qed = T`, electrons and positrons use the
  field-dependent one-loop anomalous magnetic moment $a(\chi_e)$.
- **Spin- and polarisation-resolved nonlinear Compton scattering and
  nonlinear Breit–Wheeler pair creation** (`use_spin_qed = T`). The
  emission rate and photon spectrum, the pair-creation rate and energy
  split, the emitting lepton's spin after emission, the emitted photon's
  polarisation and the spins of the created pairs all depend on the
  particles' spins and polarisations. Rates are evaluated in the locally
  constant crossed-field approximation (LCFA).
- **No-event evolution.** Particles that survive a step without emitting
  or decaying are also updated: states with a larger event rate are
  depleted faster, so a population becomes polarised even without
  events.
- **Polarised linear Breit–Wheeler pair creation**
  (`LBW_polarisation = T`). The collision rate, pair angles and mean pair
  spins depend on the Stokes vectors of both photons.
- **Vacuum birefringence** (`vacuum_birefringence = T`). The local
  one-loop phase rotates the Stokes vector of each moving photon.
- **Polarised Bethe–Heitler pair creation and bremsstrahlung**
  (`bh_spin_transfer = T` and `brem_spin_polarisation = T` in the
  bremsstrahlung block), from the screened Olsen–Maximon
  cross-sections.[^3]

As for the quantum nonlinearity parameters, the EPOCH variable $\eta$ is
$\chi_e$ and the variable $\chi$ is $\chi_\gamma/2$.

# Compiling

The package is enabled with the compiler flag **`-DSPIN`**:

```perl
DEFINES += $(D)SPIN
```

The QED processes also need **`-DPHOTONS`**, and the Bethe–Heitler and
bremsstrahlung options need **`-DBREMSSTRAHLUNG`**. Rebuild from clean
(`make clean`) after changing the flags. Do not enable
**`-DTRIDENT_PHOTONS`** with this package: the trident process is not
spin-resolved and its pairs are always unpolarised.

The new lookup tables are in `src/physics_packages/TABLES` of each code,
with EPOCH's other QED tables. If you run outside the code's directory,
point `qed_table_location` at that directory. A one-off warning that an
argument is "outside the range of the table" is normal: low-energy
photons have $\chi$ below the table's lower limit, where their decay rate
is zero anyway.

Reflecting and thermal walls act on spins and polarisations at every
boundary the code has.

# Lepton spin: the species block {#lepton_spin}

- `spin_x`, `spin_y`, `spin_z` - Direction of the initial spin, along
  EPOCH's $x$, $y$ and $z$ axes. The vector is normalised, so every
  particle starts fully polarised along it.

- `spin = uniform` - Each particle gets an independent random direction
  (an unpolarised beam). This is the default when no `spin_*` key is
  given. Writing `spin = uniform` together with a `spin_*` vector is an
  error.

- `spin = directed` - Optional with `spin_x`, `spin_y` and `spin_z`.
  Without them it is an error.

- `anomalous_magnetic_moment` - The anomalous moment $a = (g-2)/2$. It
  overrides the value set by `identify`.

The anomalous moment is set automatically by `identify`:

- $a = \alpha/2\pi$ for every electron and positron type (`electron`,
  `positron`, `bw_electron`, `trident_positron` and so on);
- $1.16592\times10^{-3}$ for muons and antimuons;
- the proton value for `proton`;
- other charged species (for example non-hydrogen ions) need
  `anomalous_magnetic_moment`, otherwise EPOCH prints a warning and uses
  $a = 0$.

With `use_qed = T`, electrons and positrons instead use the
field-dependent one-loop moment $a(\chi_e)$ in the precession. It is 9%
below $\alpha/2\pi$ at $\chi_e = 0.1$ and about half of it at
$\chi_e = 1$.

An electron beam polarised along $y$:

```perl
begin:species
   name = electron
   identify:electron
   number_density = n_beam
   drift_x = u0 * me * c
   spin_y = 1
end:species
```

Particles injected through the boundaries, by injectors, by the moving
window or by ionisation take their spin from their species' settings.
Particles created by QED take their spin from the QED event if
`use_spin_qed = T`, and start unpolarised otherwise. Particles read with
the species block's file loader get the species' spin (or polarisation)
if the block sets one, and are unpolarised otherwise; spins cannot yet be
read from the files themselves.

# Photon polarisation {#photon_polarisation}

## The polarisation basis

A photon's polarisation is stored as a Stokes vector
$\boldsymbol\xi = (\xi_1, \xi_2, \xi_3)$, defined relative to two
reference axes perpendicular to the photon's direction $\hat{\mathbf n}$:

$$
\hat{\mathbf r}_1 = \frac{\hat{\mathbf z}\times\hat{\mathbf n}}{|\hat{\mathbf z}\times\hat{\mathbf n}|},
\qquad
\hat{\mathbf r}_2 = \hat{\mathbf n}\times\hat{\mathbf r}_1 .
$$

When $|\hat{\mathbf z}\times\hat{\mathbf n}| < 10^{-12}$, the code
instead projects $\hat{\mathbf x}$ perpendicular to $\hat{\mathbf n}$ to
define $\hat{\mathbf r}_1$. For a photon moving in the $x$–$y$ plane (the
simulation plane in 2D), $\hat{\mathbf r}_1$ is the in-plane direction
obtained by turning $\hat{\mathbf n}$ by 90° from $+x$ towards $+y$, and
$\hat{\mathbf r}_2 = +\hat{\mathbf z}$. For a photon moving along $+x$,
the axes are $(+\hat{\mathbf y}, +\hat{\mathbf z})$; along $+y$ they are
$(-\hat{\mathbf x}, +\hat{\mathbf z})$.

| component | +1 means | −1 means |
|-----------|----------|----------|
| $\xi_1$ | linear, along $\hat{\mathbf r}_1$ | linear, along $\hat{\mathbf r}_2$ |
| $\xi_2$ | circular, positive helicity | circular, negative helicity |
| $\xi_3$ | linear, along $(\hat{\mathbf r}_1 - \hat{\mathbf r}_2)/\sqrt2$ | linear, along $(\hat{\mathbf r}_1 + \hat{\mathbf r}_2)/\sqrt2$ |

The length $P = |\boldsymbol\xi| \le 1$ is the degree of polarisation;
$\boldsymbol\xi = 0$ is unpolarised. Positive helicity means the photon's
spin points along its motion; it is called right-circular in the IEEE
(engineering) convention and left-circular in the traditional optics
convention.

A photon linearly polarised to degree $P_L$ along the angle $\psi$
(measured from $\hat{\mathbf r}_1$ towards $\hat{\mathbf r}_2$) and
circularly polarised to degree $P_C$ (positive for positive helicity) has

$$
\xi_1 = P_L\cos 2\psi, \qquad \xi_2 = P_C, \qquad \xi_3 = -P_L\sin 2\psi,
\qquad P_L^2 + P_C^2 \le 1 .
$$

In the optics notation $(Q, U, V)/I$, with "horizontal" along
$\hat{\mathbf r}_1$ and "vertical" along $\hat{\mathbf r}_2$,
$Q/I = \xi_1$, $U/I = -\xi_3$ and $V/I = \xi_2$, where $V > 0$ is
positive helicity.

The reference axes depend only on the photon's direction, so
$\boldsymbol\xi$ does not change while a photon propagates through
vacuum. At a reflecting boundary
$(\xi_1, \xi_2, \xi_3) \to (\xi_1, -\xi_2, -\xi_3)$.

## Setting the polarisation

For photon species, `polarisation_x`, `polarisation_y` and
`polarisation_z` set $\xi_1$, $\xi_2$ and $\xi_3$.

- **They are not Cartesian components.** They are aliases of `spin_x`,
  `spin_y` and `spin_z`, but the `polarisation_*` spelling makes a deck
  easier to read.
- The vector is used as given and is **not** normalised: a length below
  one means partial polarisation. A length above one is an error, and so
  is `polarisation = uniform`.
- With no keys the species is unpolarised.

| photons along $+x$, wanted state | keys |
|----------------------------------|------|
| linear along $y$ | `polarisation_x = 1` |
| linear along $z$ | `polarisation_x = -1` |
| linear along $(\hat{\mathbf y} + \hat{\mathbf z})/\sqrt2$ | `polarisation_z = -1` |
| linear at angle $\psi$ from $y$ towards $z$ | `polarisation_x = cos(2 * psi)`, `polarisation_z = -sin(2 * psi)` |
| circular, positive helicity | `polarisation_y = 1` |
| 50% linear along $y$ | `polarisation_x = 0.5` |
| unpolarised | (no keys) |

```perl
begin:species
   name = gamma_beam
   identify:photon
   number_density = n_gamma
   drift_x = e_gamma * me * c
   polarisation_x = 1
end:species
```

# QED block options {#qed_block_options}

These keys go in the [QED block][Input_deck_qed].

- `use_spin_qed` - Logical flag for spin- and polarisation-resolved
  nonlinear Compton scattering and nonlinear Breit–Wheeler pair creation.
  Needs `use_qed = T`, and cannot be combined with classical or
  semiclassical (continuous) emission. "spin_qed" is accepted as an
  alias. The default is "F".

- `spin_final_states` - How the spin and polarisation after an event are
  stored. With "collapse" each particle is put into a definite state,
  $|\mathbf S| = 1$ and $|\boldsymbol\xi| = 1$. With "mean" each particle
  stores the average state, $|\mathbf S| \le 1$ and
  $|\boldsymbol\xi| \le 1$; a vector shorter than one is then a
  mixed-state expectation value. The two modes give the same single-event
  marginals when averaged over collapse draws, but need not give the same
  correlations, distributions or later nonlinear observables. The default
  is "collapse".

- `spin_second_order_depth` - Logical flag. If "T", the spin-dependent
  optical depth is updated with the frozen-rate two-state survival
  probability per step, which is more accurate when the rate changes
  substantially within a step. This matters only when the optical depth
  used per step is not small. The default is "F".

- `use_nlcs_quantile_tables` - Logical flag. If "T", spin-resolved
  photon energies are sampled from inverse-CDF tables; "F" restores an
  older, coarser sampler for comparison. The default is "T".

- `LBW_polarisation` - Logical flag for polarisation-resolved linear
  Breit–Wheeler pair creation: cross-section, pair angles, mean pair
  spins and the update of photons that do not convert. Needs
  `linear_breit_wheeler = T` and **`-DSPIN`**, but not
  `use_spin_qed = T`. The default is "F".

- `LBW_survivor_scheme` - With the survivor update enabled, "step"
  filters every photon each step and "candidate" filters both photons of
  each candidate collision. The default is "step".

- `vacuum_birefringence` - Logical flag. If "T", the Stokes vectors of
  moving photons are rotated by the local LCFA one-loop phase. Needs
  **`-DSPIN`**, `use_qed = T`, `photon_dynamics = T` and
  `photon_polarisation = T`, but not `produce_pairs` or `use_spin_qed`.
  With pair creation enabled, use `use_spin_qed = T` and
  `pair_tables = lcfa` for a consistent complex polarisation operator;
  otherwise EPOCH prints a warning. The default is "F".

- `pair_tables` - Nonlinear Breit–Wheeler tables: "legacy" (EPOCH's
  original rate and energy split, from an analytical approximation) or
  "lcfa" (from the exact LCFA formula). The legacy rate is 1–18% below
  the exact one, depending on $\chi$, so "lcfa" gives more pairs; the
  positron number rose by about 10% in one benchmark collision. With
  `use_spin_qed = T`, "legacy" restores only the legacy rate; the energy
  split still comes from the polarised spectra. The default is "lcfa"
  when `use_spin_qed = T` and "legacy" otherwise.

- `use_emission_substeps` - Follows photon emission event by event
  within each time step; see the [QED block][Input_deck_qed__substeps].
  It is on by default and applies with or without spin.

A minimal QED block:

```perl
begin:qed
   use_qed = T
   qed_start_time = 0
   produce_photons = T
   produce_pairs = T
   photon_dynamics = T
   use_radiation_reaction = T
   use_spin_qed = T
end:qed
```

# Bremsstrahlung block options {#bremsstrahlung_block_options}

These keys go in the [bremsstrahlung block][Input_deck_bremsstrahlung].
Both processes need **`-DBREMSSTRAHLUNG`** and **`-DSPIN`** (polarised
bremsstrahlung also **`-DPHOTONS`**), and neither needs `use_spin_qed`.
They are high-energy, small-angle models of the screened nuclear
processes of Olsen and Maximon,[^3] not laser-field processes.

- `bh_spin_transfer` - Logical flag. If "T", the spins of
  Bethe–Heitler pairs are set from the photon's polarisation. Needs
  `use_bremsstrahlung = T` and `use_bethe_heitler = T`. The default is
  "F".

- `brem_spin_polarisation` - Logical flag. If "T", bremsstrahlung
  photons get a Stokes vector and the emitting electron a new spin.
  Needs `produce_photons = T`, `use_bremsstrahlung_recoil = T`,
  `use_brem_scatter = T`, `photon_weight = 1` and
  `photon_polarisation = T` (QED block); `use_plasma_screening` and
  `use_positron_brem` must be "F". The default is "F".

- `brem_spin_energy_min` - Lowest photon energy of a polarised
  bremsstrahlung event, at least 1 keV. This is a physical cut on the
  events, not the output cut `photon_energy_min`. The default is 1 MeV.

**Bethe–Heitler pair spins.** The model applies to photons of at least
20 MeV that make a pair with both leptons at energies of at least
$10\ m_e c^2$; other pairs are created unpolarised. The pair's
helicities follow the screened Olsen–Maximon kernel (their Eqs. 10.8 and
10.11): the photon's circular component $\xi_2$ drives the mean
helicities, and the correlation $C_{zz}$ of the two helicities is present
even for an unpolarised photon. With `spin_final_states = mean` each
lepton keeps its mean helicity; with "collapse" the two helicities are
drawn as $\pm1$ jointly, with their correlation. For a linearly
polarised photon the pair's azimuth around the photon direction follows
the polarisation (Eq. 10.1), measured from $\hat{\mathbf r}_1$. With
`photon_polarisation = F` photons are treated as unpolarised here too.

Only longitudinal spins are given (no transverse spins or full pair
density matrix); the kernel is integrated over the final directions; the
pair rate is EPOCH's existing fit, which includes atomic electrons, while
the spin kernel is nuclear. Use it for high-$Z$, stationary targets. The
condition on both lepton energies leaves the most strongly polarised
positrons, those that take nearly all the photon's energy, unpolarised:
check the fraction of pairs it excludes before comparing with
polarimetry.

**Polarised bremsstrahlung.** For electrons with
$50 \le \gamma \le 10^8$ whose final $\gamma$ is at least 10, the photon
energy and direction are drawn from the screened Olsen–Maximon
cross-section (Eqs. 5.7, 6.29–6.32 and 7.2), which reproduces Tsai's
complete-screening spectrum. Photons softer than `brem_spin_energy_min`
are not emitted. Electrons outside this range use EPOCH's unpolarised
bremsstrahlung. The photon gets the mean Stokes vector of the event: a
linear polarisation set by the emission geometry and a circular part
transferred from the electron's spin. The electron's spin is replaced by
its mean spin after the event. An event changes the electron's momentum
and spin even when `photon_energy_min` keeps the photon out of the
simulation.

The stored states are mean (marginal) states, with no electron–photon
correlation; the cross-section does not depend on spin in this
approximation, so there is no survivor update; atomic-electron
bremsstrahlung and the medium are not included.

```perl
begin:bremsstrahlung
   use_bremsstrahlung = T
   produce_photons = T
   use_bremsstrahlung_recoil = T
   use_brem_scatter = T
   use_bethe_heitler = T
   bh_spin_transfer = T
   brem_spin_polarisation = T
   brem_spin_energy_min = 1.0 * mev
end:bremsstrahlung
```

# Output {#output}

Each particle carries one vector, which EPOCH can write out in two
forms, requested in the [output block][Input_deck_output_block] like any
particle variable ($y$ and $z$ likewise):

| output block key | SDF variable | content |
|------------------|--------------|---------|
| `spin_x`, `spin_x_lab`, `polarisation_x`, `polarisation_x_cartesian` | `Spin_x_lab` | lab frame: leptons $\mathbf a$, photons $\mathbf v$ (see below) |
| `spin_x_rf`, `polarisation_x_ref` | `Spin_x_rf` | stored: leptons $\mathbf S$ (rest frame), photons $(\xi_1, \xi_2, \xi_3)$ |

```perl
begin:output
   dt_snapshot = 10 * femto
   particles = always
   px = always
   py = always
   pz = always
   particle_weight = always
   spin_x = always
   spin_y = always
   spin_z = always
   spin_x_rf = always
   spin_y_rf = always
   spin_z_rf = always
end:output
```

All species use the same keys; whether a species is a lepton or a photon
decides what the lab-frame form means. The stored vector is always
written to restart dumps and is what a restart reads back; the lab-frame
vector is never read.

Each macro-particle represents many real particles, so a vector shorter
than one gives the degree of polarisation of the real particles it
represents. Average spins and Stokes vectors with the particle weights.

## Leptons

**Stored (`Spin_*_rf`).** The spin vector $\mathbf S$ in the particle's
rest frame, reached from the lab by a pure boost, with components along
EPOCH's $x$, $y$ and $z$ axes. $|\mathbf S| = 1$ is a fully polarised
particle; $|\mathbf S| < 1$ occurs in "mean" mode and for unpolarised
created particles, which have $\mathbf S = 0$. The beam polarisation is
the weighted average $\langle\mathbf S\rangle$. The longitudinal
polarisation (helicity) is $\mathbf S\cdot\hat{\mathbf p}$.

**Lab frame (`Spin_*_lab`).** The spatial part $\mathbf a$ of the spin
four-vector in the lab frame, obtained by boosting $(0, \mathbf S)$:

$$
\mathbf a = \mathbf S + \frac{\mathbf u\cdot\mathbf S}{\gamma + 1}\mathbf u,
\qquad a^0 = \mathbf u\cdot\mathbf S,
\qquad \mathbf u = \frac{\mathbf p}{m c}, \quad \gamma = \sqrt{1 + u^2} .
$$

The part of $\mathbf S$ transverse to the motion is unchanged, while the
longitudinal part is multiplied by $\gamma$, so $\mathbf a$ is not
bounded by one: a fully polarised electron with $\gamma = 1000$ and
positive helicity has $|\mathbf a| = 1000$. The invariant is
$|\mathbf a|^2 - (a^0)^2 = |\mathbf S|^2$, and
$\mathbf S = \mathbf a - \mathbf u (\mathbf u\cdot\mathbf a)/[\gamma(\gamma+1)]$.
For degrees of polarisation and beam averages use $\mathbf S$: in
$\langle\mathbf a\rangle$ the most energetic particles dominate the
longitudinal part.

## Photons

**Stored (`Spin_*_rf`).** The Stokes vector $(\xi_1, \xi_2, \xi_3)$ on
the reference axes defined [above](#photon_polarisation). These are not
Cartesian components. Stokes vectors of independent photons add, so the
beam's Stokes vector is the weighted average $\langle\boldsymbol\xi\rangle$.
This is meaningful when the photons move in similar directions, since
the reference axes follow each photon's direction; for a broad angular
distribution, average over narrow angular bins. From any $\boldsymbol\xi$,
the degree of linear polarisation is $P_L = (\xi_1^2 + \xi_3^2)^{1/2}$,
its angle from $\hat{\mathbf r}_1$ towards $\hat{\mathbf r}_2$ is
$\psi = \frac12 \mathrm{atan2}(-\xi_3, \xi_1)$, and the degree of
circular polarisation is $P_C = \xi_2$.

**Lab frame (`Spin_*_lab`).** The Cartesian vector

$$
\mathbf v = P_L\hat{\mathbf e} + \xi_2\hat{\mathbf n},
\qquad
\hat{\mathbf e} = \pm(\cos\psi\ \hat{\mathbf r}_1 + \sin\psi\ \hat{\mathbf r}_2),
$$

where $\hat{\mathbf n}$ is the photon's direction. The part transverse
to $\hat{\mathbf n}$ is the linear polarisation: its direction is the
polarisation axis and its length is $P_L$. Because the axis is a line,
the sign of $\hat{\mathbf e}$ is chosen so that its largest Cartesian
component is positive. The part along $\hat{\mathbf n}$ is the circular
polarisation, $\mathbf v\cdot\hat{\mathbf n} = \xi_2$, and
$|\mathbf v| = P$. A photon moving along $+x$ and linearly polarised
along $y$ has $\mathbf v = (0, 1, 0)$; along $z$, $(0, 0, 1)$; with
positive helicity, $(1, 0, 0)$.

**Do not average $\mathbf v$ over photons** to obtain a beam
polarisation: the sign convention for $\hat{\mathbf e}$ can give nearly
equal axes opposite signs, for example $(0, 0.71, -0.70)$ and
$(0, -0.70, 0.71)$. Average the stored Stokes vector instead. The
circular part $\mathbf v\cdot\hat{\mathbf n}$ can be averaged safely.

## Example analysis

The following Python script uses [sdf-xarray][sdf_xarray] and assumes
the output block above.

```python
import numpy as np
import sdf_xarray as sdfxr

ds = sdfxr.open_dataset("0010.sdf", keep_particles=True)


def get(var, sp):
    return ds[f"Particles_{var}_{sp}"].values


def vec(var, sp):
    return np.array([get(var % c, sp) for c in "xyz"])


# Electrons: beam polarisation and mean helicity (rest frame)
w = get("Weight", "electron")
s = vec("Spin_%s_rf", "electron")
p = vec("P%s", "electron")
p_hat = p / np.linalg.norm(p, axis=0)
s_mean = np.average(s, axis=1, weights=w)
helicity = np.average((s * p_hat).sum(0), weights=w)

# Photons: beam Stokes vector and polarisation ellipse
w = get("Weight", "photon")
xi1, xi2, xi3 = np.average(vec("Spin_%s_rf", "photon"), axis=1, weights=w)
p_lin = np.hypot(xi1, xi3)
psi = 0.5 * np.degrees(np.arctan2(-xi3, xi1))
print(f"P_L = {p_lin:.3f} at {psi:.1f} deg, P_C = {xi2:.3f}")
ds.close()
```

# Switches for testing {#switches_for_testing}

These keys isolate individual processes, approximations and numerical
updates for tests and debugging. Their defaults give the normal
behaviour; other settings can change the physics and should be reported
with any results.

- `use_tbmt` (control block) - "F" turns off spin precession in the
  particle push. The QED spin physics is unaffected. The default is "T".

- `spin_no_transition` (QED block) - "F" turns off the update of
  particles that do not emit or decay. The default is "T".

- `spin_nlcs` (QED block) - Photon emission: "resolved" (default),
  "unpolarised", "off" or "photon_only".

- `spin_nbw` (QED block) - Pair creation: "resolved" (default),
  "unpolarised" or "off".

- `photon_polarisation` (QED block) - "F" makes emitted photons
  unpolarised and treats photons as unpolarised for nonlinear pair
  creation, linear Breit–Wheeler and Bethe–Heitler; it also turns off
  their survivor-polarisation update. The default is "T".

- `radiative_spin_flip` (QED block) - "F" keeps the emitting lepton's
  spin unchanged at an emission event. Spin-dependent emission rates,
  T-BMT and survivor updates remain active. The default is "T".

- `use_chi_dependent_moment` (QED block) - "F" makes electrons and
  positrons keep their constant anomalous moment in the precession
  instead of $a(\chi_e)$, for comparison with constant-$a$ theory. The
  default is "T".

- `LBW_pol_cross_section`, `LBW_pol_angles`, `LBW_pair_spin`,
  `LBW_survivor_update` (QED block) - With `LBW_polarisation = T`, "F"
  uses, respectively, the unpolarised collision cross-section (and turns
  off the survivor update), unpolarised pair angles, zero spin for new
  pairs, and unchanged Stokes vectors for photons that do not convert.
  All default to "T"; setting one without `LBW_polarisation = T` is an
  error.

- `spin_bh` (bremsstrahlung block) - Bethe–Heitler pair spins:
  "resolved" (default), "unpolarised" (the pair of an unpolarised photon,
  helicity correlation only) or "off" (zero spins).

- `bh_spin_screening` (bremsstrahlung block) - "F" uses the unscreened
  Bethe–Heitler spin kernel. The default is "T".

- `bh_spin_correlation` (bremsstrahlung block) - "F" collapses the two
  helicities independently ($C_{zz} = 0$). The default is "T".

- `bh_pol_azimuth` (bremsstrahlung block) - "F" gives a uniform pair
  azimuth for linearly polarised photons. The default is "T".

The four Bethe–Heitler switches need `bh_spin_transfer = T`; setting one
without it is an error. `spin_no_transition`, `spin_nlcs` and `spin_nbw`
need `use_spin_qed = T`; for photons, `spin_nbw` and the survivor update
also need `produce_pairs = T`.

- "unpolarised" treats that process exactly as with `use_spin_qed = F`:
  it neither depends on nor changes spins and polarisations.
- "off" removes its events altogether. Unless `spin_no_transition = F`
  is also set, its survivor update still uses the process rate; this
  combination is a diagnostic control, not a self-consistent model.
- In both cases particles that do not emit or decay are still polarised,
  unless `spin_no_transition = F`.
- "photon_only" gives each photon the polarisation emitted by an
  unpolarised lepton, at the spin-averaged rate. Lepton spins are never
  changed by emission and leptons get no no-event update. Together with
  `immobile = T` on the emitting species this gives a photon source with
  fixed $\gamma$ and $\chi$, for example for synchrotron spectra.

The uniform external fields of the [fields block][Input_deck_fields]
(`ex_external` to `bz_external`) are also useful for spin tests.

# Examples {#examples}

The examples are `epoch2d` decks. For `epoch1d` remove `ny`, `y_min`,
`y_max`, the $y$ boundaries and $y$ from any spatial profile; for
`epoch3d` add `nz`, `z_min`, `z_max`, the $z$ boundaries and $z$ to the
laser and density profiles. The spin, polarisation and QED keys stay the
same.

## Spin precession only

Electrons gyrate in a uniform magnetic field along $z$. The spin starts
along the velocity and turns with it in the $x$–$y$ plane. Because of
the anomalous moment, the spin gains an angle $a\gamma\omega_c t$ on the
velocity, where $\omega_c$ is the relativistic cyclotron frequency.
After 1 ps the electrons have made about 2.8 turns and the spin leads
the velocity by about 0.20 rad.

```perl
begin:constant
   g0 = 10
   u0 = sqrt(g0^2 - 1)
   b0 = 1000.0
end:constant

begin:control
   nx = 32
   ny = 32
   x_min = 0
   x_max = 3.2 * micron
   y_min = 0
   y_max = 3.2 * micron
   t_end = 1 * pico
end:control

begin:boundaries
   bc_x_min = periodic
   bc_x_max = periodic
   bc_y_min = periodic
   bc_y_max = periodic
end:boundaries

begin:fields
   bz = b0
end:fields

begin:species
   name = electron
   identify:electron
   npart_per_cell = 4
   number_density = 1.0
   temperature = 0
   drift_x = u0 * me * c
   spin_x = 1
end:species

begin:output
   dt_snapshot = 100 * femto
   particles = always
   px = always
   py = always
   spin_x = always
   spin_y = always
   spin_z = always
end:output
```

## Polarised electron beam colliding with a laser

A 5 GeV electron beam, polarised along $+z$, collides head-on with a
$10^{22}\ \mathrm{W\ cm^{-2}}$ laser pulse. The spin-dependent photon
emission, the photons' polarisation, their decay into pairs, the pair
spins and the polarisation of particles that do not emit are all
resolved. In a test run on 8 cores (20 s), the beam polarisation along
$z$ fell from 1 to 0.55, the photons came out 56% linearly polarised
along the laser's electric field ($\langle\xi_1\rangle = 0.56$), and
about 3000 pairs were created.

```perl
begin:constant
   lambda0 = 0.8 * micron
   g0 = 1.0e4
   u0 = sqrt(g0^2 - 1)
   n_beam = 1.0e24
end:constant

begin:control
   nx = 600
   ny = 300
   x_min = -15 * micron
   x_max = 15 * micron
   y_min = -7.5 * micron
   y_max = 7.5 * micron
   t_end = 80 * femto
end:control

begin:boundaries
   bc_x_min = open
   bc_x_max = simple_laser
   bc_y_min = open
   bc_y_max = open
end:boundaries

begin:laser
   boundary = x_max
   intensity_w_cm2 = 1.0e22
   lambda = lambda0
   pol_angle = 0.0
   profile = gauss(y, 0, 3 * micron)
   t_profile = gauss(time, 40 * femto, 15 * femto)
end:laser

begin:qed
   use_qed = T
   qed_start_time = 0
   produce_photons = T
   produce_pairs = T
   photon_dynamics = T
   use_radiation_reaction = T
   use_spin_qed = T
end:qed

begin:species
   name = electron
   identify:electron
   nparticles = 20000
   number_density = if((x gt -14 * micron) and (x lt -12 * micron) \
       and (abs(y) lt 1 * micron), n_beam, 0)
   temperature = 0
   drift_x = u0 * me * c
   spin_z = 1
end:species

begin:species
   name = photon
   identify:photon
   nparticles = 0
end:species

begin:species
   name = bw_electron
   identify:bw_electron
   nparticles = 0
end:species

begin:species
   name = bw_positron
   identify:bw_positron
   nparticles = 0
end:species

begin:output
   dt_snapshot = 20 * femto
   particles = always
   px = always
   py = always
   pz = always
   particle_weight = always
   spin_x = always
   spin_y = always
   spin_z = always
end:output
```

# Limitations {#limitations}

- `use_spin_qed = T` cannot be combined with classical or semiclassical
  (continuous) emission; EPOCH stops with an error.
- Linear Breit–Wheeler pairs are polarised only with
  `LBW_polarisation = T`, and Bethe–Heitler pairs only with
  `bh_spin_transfer = T`; otherwise they are created unpolarised.
  Trident pairs are always unpolarised.
- With `use_spin_qed = F`, spins still precess (and $a(\chi_e)$ is still
  used with `use_qed = T`), but emission and pair creation ignore them,
  and newly created particles are unpolarised.
- For photons, prefer the `polarisation_*` names in decks, and remember
  that `Spin_*_rf` holds $(\xi_1, \xi_2, \xi_3)$, not Cartesian
  components.

# References

<references />

[^1]: Z. Chen, D. Gorlova and C. P. Ridgers, "Spin- and
    polarisation-resolved QED in the particle-in-cell code EPOCH," in
    preparation.

[^2]: Q. Qian, "A polarized strong-field QED kinetic framework for
    simulating relativistic laser-plasma interactions," PhD thesis,
    University of Michigan, 2025
    [doi:10.7302/28139](https://doi.org/10.7302/28139).

[^3]: H. Olsen and L. C. Maximon, "Photon and electron polarization in
    high-energy bremsstrahlung and pair production with screening,"
    Phys. Rev., vol. 114, p. 887-904, 1959
    [doi:10.1103/PhysRev.114.887](https://doi.org/10.1103/PhysRev.114.887).


<!-- ########################  Cross references  ######################## -->


[Input_deck]: /documentation/input_deck/input_deck
[Input_deck_qed]: /documentation/input_deck/input_deck_qed
[Input_deck_qed__substeps]: /documentation/input_deck/input_deck_qed#emission_substeps
[Input_deck_bremsstrahlung]: /documentation/input_deck/input_deck_bremsstrahlung
[Input_deck_species]: /documentation/input_deck/input_deck_species
[Input_deck_output_block]: /documentation/input_deck/input_deck_output_block
[Input_deck_fields]: /documentation/input_deck/input_deck_fields
[sdf_xarray]: https://github.com/epochpic/sdf-xarray
