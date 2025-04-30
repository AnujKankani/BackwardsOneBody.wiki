# Waveform Types

BOB supports generating different waveform types with various assumptions:

## Psi4
- Finite `t0`, auto-calculated `Omega_0`
- `t0 = -inf`, `Omega_0 = Omega_ISCO`
- `t0 = -inf`, best-fit `Omega_0`
- Strain: `|h| = |psi4| / (w_BOB^2)`

## News
- Finite `t0`, auto-calculated `Omega_0`
- `t0 = -inf`, `Omega_0 = Omega_ISCO`
- `t0 = -inf`, best-fit `Omega_0`
- Strain: `|h| = |N| / (w_BOB)`

## Strain
- Finite `t0`, auto-calculated `Omega_0`
- `t0 = -inf`, `Omega_0 = Omega_ISCO`
- `t0 = -inf`, best-fit `Omega_0`
