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

`(2, 1, 0)` \kappa < 0.6 (not for aligned spins), BH Mass > 22

`(1, 0,-1)` \kappa < 0.0 (now pushed to much lower values), m1 > 20

`(-1, 0,-2)` There are hardly any points, but detectable if we are extraordinarily lucky.
 
### Detecting 2 modes 
Find the plots [here](https://github.com/soham1112/SpinTaylorF2-PE/tree/master/updates/Only_2_modes_snr_gr_than_8).
> Quick summary: (2,-1), (2,-2), (1,-2), (0,-2) combinations are **not** detectable.

`(2, 1)` m1 > 12, \kappa < 0.8

`(2, 0)`  \kappa < 0.6, m1 > 19. Approximately bails out (2,1,0) in the above section.

`(1, 0)`  \kappa< 0.6, m1> 12

`(0, -1)` \kappa < -0.2, m1 > 20

`(-1, 1)` \kappa <0.2, m1 > 12

`(-1,-2)` m1 > 30, \kappa < -0.3, \chi_1 >0.4 (Expected highly precessing and heavy systems)

_> BH mass and spin alignment are the dominant factors in determining the overlap of the modes. Spin doesn't seem to play as crucial a role._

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
* We can also detect 3 modes in certain cases, but that's additional information, and doesn't say much (or we couldn't relate to) the physics of the system.

# Computing probabilities 

After scaling the distances and setting the SNR threshold at 5 we found the probabilities to be

### 2 modes

`2 	1 	 :	 0.0219`

`2 	0 	 :	 0.00712`

`2 	-1 	 :	 0.00196`

`2 	-2 	 :	 0.0008`

`1 	0 	 :	 0.01192`

`1 	-1 	 :	 0.00954`

`1 	-2 	 :	 0.0013`

`0 	-1 	 :	 0.0054`

`0 	-2 	 :	 0.00098`

`-1 	-2 	 :	 0.00166`

### 3 modes

`2 	1 	0 	 :	 0.0057`

`2 	1 	-1 	 :	 0.00232`

`2 	1 	-2 	 :	 0.00058`

`2 	0 	-1 	 :	 0.00162`

`2 	0 	-2 	 :	 0.00036`

`2 	-1 	-2 	 :	 0.0006`

`1 	0 	-1 	 :	 0.00446`

`1 	0 	-2 	 :	 0.00058`

`1 	-1 	-2 	 :	 0.00098`

`0 	-1 	-2 	 :	 0.00082`