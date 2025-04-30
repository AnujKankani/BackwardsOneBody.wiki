The raw BOB waveform will likely be out of phase with the NR waveform. Several options exist for phase alignment. By default, the BOB waveform will phase align with the NR waveform 10M after the peak of the NR waveform. 

Phase alignment can be turned off by setting `perform_phase_alignment=False`

The time of the phase alignment can be changed to, for example, 20M after the peak time by setting `phase_alignment_time = 20`

We can also phase align through a least squares fit. This will also perform a least squares fit for Omega_0 and can only be done if t0=-inf (which is the default option). Setting `optimize_Omega0_and_Phi0 = True` will activate this option.

If you want to obtain the strain by building BOB for psi4 or the news, `optimize_Omega0_and_Phi0 = True` will perform a least squares fit against the NR psi4/news data. The final strain waveform will then be aligned in phase with the NR strain data at the time set through `phase_alignment_time', which defaults to 10M after the time of the peak strain. The ideal choice for this scenario would be to set `optimize_Omega0 = True` instead, so that only Omega_0 is best fit and the phase alignment is done at the end at a set time.