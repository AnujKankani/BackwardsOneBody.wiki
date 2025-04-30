The raw BOB waveform will likely be out of phase with the NR waveform. Several options exist for phase alignment. By default, the BOB waveform will phase align with the NR waveform 10M after the peak of the NR waveform. 

Phase alignment can be turned off by setting
 `perform_phase_alignment=False`

The time of the phase alignment can be changed to, for example, 20M after the peak time by setting
 `phase_alignment_time = 20`

We can also phase align through a least squares fit. This will also perform a least squares fit for Omega_0 and can only be done if t0=-inf (which is the default option). Setting 
`optimize_Omega0_and_Phi0 = True` 
will activate this option.