# Waveform Types

BOB can come in many flavors, and we support all known versions. The amplitude evolution can be assumed to describe psi4, news or strain. Depending on what the amplitude describes, the BOB frequency evolution will also change.

If the BOB amplitude best describes [] the following sub-flavors are supported.

## Psi4
- Finite `t0`, auto-calculated `Omega_0` from the provided NR data
- `t0 = -inf`, `Omega_0 = Omega_ISCO`
- `t0 = -inf`, best-fit `Omega_0`
- Strain: `|h| = |psi4| / (w_BOB^2)`
- News: `|N| = |psi4| / (w_BOB)`

## News
- Finite `t0`, auto-calculated `Omega_0`
- `t0 = -inf`, `Omega_0 = Omega_ISCO`
- `t0 = -inf`, best-fit `Omega_0`
- Strain: `|h| = |N| / (w_BOB)`

## Strain
- Finite `t0`, auto-calculated `Omega_0`
- `t0 = -inf`, `Omega_0 = Omega_ISCO`
- `t0 = -inf`, best-fit `Omega_0`
