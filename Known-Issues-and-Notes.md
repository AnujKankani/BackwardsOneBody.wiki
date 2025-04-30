# Known Issues & Notes

- Using a finite `t0` may result in imaginary frequencies for `Omega_0`.
    - **Workaround:** Adjust `t0` or check your input data.
- For news with finite `t0`, phase integration is numerical due to the lack of a closed-form solution.
- The code is under active development and may contain bugs.
