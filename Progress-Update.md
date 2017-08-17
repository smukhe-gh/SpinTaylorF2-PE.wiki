# SpinTaylorF2 Update
Last Updated: 17.08.2017

## Investigations
The goal was to investigate:
1. How many modes can be detected at the same time? Can we detect (SNR > 8) 3 modes in any case?
2. If we can detect more than 2 modes at once, in what n-volume of the 5-dimensional parameter space do are these modes visible together? 

Why did we want to investigate this?

* Detecting at least 2 modes is crucial for inferring the angular parameters in the sky. With 3 modes, you'll have redundancy, and therefore, hopefully, a narrower bound on the error.
* Because it's new; no one has said anything about this before...

What we computed?
* Computed the SNR of all the modes with the full waveform, in **certain** combinations of 2-dimensional parameter spaces, that are subsets of the entire parameter space, and then plotted the SNR space.
* To claim detectability, we used SNR_m > 8.

## Results
All the codes and figures are in [Dropbox](https://www.dropbox.com/sh/lgdmi5o3jnno8pm/AABAiDOgL_NYivvmnQgr7xKWa?dl=0). The following are Atmjeet's observations:

### Detecting 3 modes 
Find the plots [here](https://github.com/soham1112/SpinTaylorF2-PE/tree/master/updates/Only_3_modes_snr_gr_than_8).
> Quick summary: (2, 1, 0), (1, 0, -1) and (-1, 0, -2) combinations are detectable.

`(2, 1, 0)`
\kappa< 0.6, m1>22, \chi_1 >.1, 1.0 < \theta_J < 2.14 (absent), 0.75<\theta_J<1, 2.14<\theta_J<2.5, \kappa-\chi_1 funnel, population density higher towards high \kappa higher m1.

`(1, 0,-1)`
\kappa> 0.1, m1> 20, \chi_1> .2, 1.0 < \theta_J < 2.14, psi_J, \alpha_0 are mostly uniform. Population density is comparable to (2, 1, 0)

`(-1, 0,-2)` 
m1>42, \chi_1> .5, \kappa <-.4 , \alpha_0 periodic contribution visible,
 
### Detecting 2 modes 
Find the plots [here](https://github.com/soham1112/SpinTaylorF2-PE/tree/master/updates/Only_2_modes_snr_gr_than_8).
> Quick summary: (2,-1), (2,-2), (1,-2), (0,-2) combinations are **not** detectable.

`(2, 1)` 
m1>12, parabolic strip around \theta_JJ for \kappa< 0.8 ,  0.75 <\theta_J< 2.25 while for
\kappa<0.6 regions in 1.25<\theta_J<1.752 is absent, Funnel structure in \chi_1-\kappa, for
\kappa<.2 nothing in present in \chi_1>.4

`(2, 0)`
\kappa < 0.6, \chi_1-\kappa -> Higher \kappa higher \chi_1 funnel structure,  \chi_1 > .15, 0.75 <\theta_J< 2.25, parabolic structure in \kappa-\theta_J plane with density higher towards  high \kappa. Psi_J shows effects in amplitude across.

`(1, 0)` 
\kappa< 0.6, \chi_1 > .1, m1> 12, .75 <\theta_J< 2.25, \alpha_0, psi_J- all

`(0, -1)`
\kappa< -.2, .75 <\theta_J< 2.25, m1> 20, Psi_J- all, \alpha_0- all SNR< 19.6, \chi_1> .25

`(-1, 1)`
\kappa <0.2, \chi_1 >.175, .75 <\theta_J< 2.25, m1>12, \alpha_0-psi_j - all

`(-1,-2)` 
m1> 30 (1 or two point above 25 also), \theta_J ~0.5 or 2.5, \kappa < -0.3, \chi_1 >0.4, High m1, high \chi_1, lower -ve \kappa

### Detecting only 1 mode
Find the plots [here](https://github.com/soham1112/SpinTaylorF2-PE/tree/master/updates/Only_1_mode_snr_gr_than_8).
Two-parameter planes:

`\alpha_0-\chi_1 `
uniform in \alpha_0. Lower \chi_1 cut-off for O_1< O_0 <O_m1 < O_m2

`\alpha_0-m1 `
uniform in \alpha_0. Lower \m1 cut-off for 8 < 10 < 15 < 22 in the same order as above

`\kapaa-\alpha_0`
uniform in \alpha_0  upper cut-off in \kappa .9 > .6 > .2> -.2 in the same order

`\kappa-\chi_1`
Low density of O_2 at \kappa <.2 , \kappa> 0.8
 O_1----- \kappa <0.8, \chi_1 >0.1
                O_0 -----  \kappa <0.6, \chi_1 > 0.3
              O_m1 ---- \kappa <.2 , \chi_1 > .3
                O_m2 -- \kappa < -.2, \chi_1 > .35
           Except O_2 and O_1 densities are higher towards high \chi_1 values and low \kappa.

`\kappa-psi_J  `
Similar \kappa trend,  along psi_j functional behaviour of amplitude. More visible for     
                O_1 and O_0

`\kappa-\theta_J`
Similar trend in \kappa. Along \theta_J: O_2 and O_0 peaks around 0 and 180. Difference is O_2 for higher \kappa O_m2 for \kappa<-0.2. O_1 , O_m1 and O_0 peaks near 90. O_1 spreads till higher \kappa and O_m1 for
\kappa <0.2 ,# O_0 peaks at 90 and has spread for lower \kappa than O_1 and much
narrower along \theta_J too.

`m1-\chi_1 `
distribution is denser for high mass and \chi_1 for O_2 <O_1<O_0<O_m1<O_m2
\kappa- m1, psi_j-\alpha_0, psi_J-\chi_1, psi_J-m1, \theta_J-\alpha_0, \theta_J-\chi_1, \theta_J-m1:  All has combined effect of individual parameters
\theta_J-Psi_J: combined effect, visible in O_2 amplitude.

## Summary 

* We can detect 2 modes in a 'reasonably' large region. Therefore, our effort to figure out the angular parameters after filtering should work.
* We can also detect 3 modes in certain cases, but that's additional information, and doesn't say much (or we coulnd't relate to) the physics of the system.