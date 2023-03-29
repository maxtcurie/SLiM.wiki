# SLiM_obj

SLiM_obj all-in-one toolbox that one will need for analysis in SLiM

## Initiate

The following script is the template for the initiate the mode_finder object. More can be found in the template page 


```
from SLiM_obj import mode_finder

mode_finder_obj=mode_finder(profile_type, profile_name,\
                            geomfile_type, geomfile_name,\
                            outputpath, inputpath,\
                            x0_min,x0_max,\
                            zeff_manual=-1,\
                            suffix='.dat',\
                            mref=2.,\
                            Impurity_charge=6.)

```

`profile_type=('pfile','ITERDB')`

`geomfile_type=('gfile','GENE_tracor')`

 `profile_name` is profile_name the name of the profile file, directory included.

`geomfile_name` is the name of the geometry file, directory included.

`suffix` is the suffix string for the output files 

`merf` is the mass of the ion in proton mass, and Dutrium is the common ion, thus `mref=2.`

`Impurity_charge `is the electric charge for the impurity ions, DIII-D has carbon as an impurity, thus the default is `Impurity_charge=6.`


## Presetted runs
### std_SLiM_calc

Standard SLiM calculations by taking the profile and calculating the frequency and growth rate of the each chosen rational surfaces 

```
std_SLiM_calc(n_min=1,n_max=8,surface_num=2,\
              Run_mode=6,peak_percent=0.2,\
              manual_fit=False,\
              NN_path='./SLiM_NN/Trained_model')
```

The toroidal mode numbers go from `n_min` to `n_max` (inclusive)

And this script will take the `surface_num` amount of rational surfaces, starting from the one that is the closest to the $\omega_{*e}$ peak. 

`Run_mode` range from 1 to 6

* `mode1`: fast mode, take the rational surfaces and calculate the $\omega_{*e}$ at the given location, and calculate the parameter for dispersion calculations, but not conducting the dispersion calculations
* `mode2`: slow mode(global), Dispersion calculation with 1 guess **with** $\omega_{*e}$ global considerations
* `mode3`: slow mode(local), Dispersion calculation with 1 guess **without** $\omega_{*e}$ global considerations
* `mode4`: slow mode manual(global), similar mode2, but with manual guesses input
* `mode5`: slow slow mode(global), similar mode2, but with much more guesses
* `mode6`: NN mode (global), 2 neural network training (stability classifier, and frequency NN) based on mode2 calculations 97% accuracy 

Time take:
* `mode1`: fast mode, 0.0001s
* `mode2`: slow mode(global),  15s
* `mode3`: slow mode(local), 15s
* `mode4`: slow mode manual(global), depends
* `mode5`: slow slow mode(global), 5min
* `mode6`: NN mode (global) neural network, 0.05s

## data stored

The following data is stored in the object for the convenience of the user. 

```
self.r_sigma
self.R_ref
self.cs_to_kHz
self.omn
self.omn_nominal
self.cs
self.rho_s
self.Lref
self.x
self.shat
self.shat_nominal
self.eta
self.ky
self.ky_nominal=
self.nu
self.zeff
self.beta
self.q
self.q_nominal
self.ome
self.ome_nominal
self.Doppler
```

## Tool
### set_xstar(xstar)
Setter for `xstar`
`set_xstar(xstar)`
### find_pedestal
`topped,midped=find_pedestal(x,p)`
Find the location for the top of the pedestal (`topped`) and the middle of the pedestal (`midped`) by calculating the derivative of the quantity `p` in the coordinate `x`


### q_scale_for_alignment
`q_scale_=q_scale_for_alignment(q_at_peak)`

Calculate the `q_scale` so that the given rational surfaces will perfectly align with $\omega_{*e}$ peak. Remember to modify other scaling parameters to the desired profile using `modify_profile` if needed, and then calculate the `q_scale`. 

### inside_freq_band_check
Under development

### profile_fit
```
ne_mid_ped, ne_ped_width, \
      ne_height,ne_edge,\
      te_mid_ped, te_ped_width,\
      te_height,te_edge\
          =profile_fit(show_plot=False)
```

Find the profiles parameter to find `ne`, and `te` with `tanh(x)`

### q_fit
`q_fit(q_order=5,show_plot=False)`

Fit q with `q_order` th order polynomial, this can be used for GENE analytical profiles simulations. 

### modify_profile

```
modify_profile(q_scale=1.,q_shift=0.,\
                    shat_scale=1.,\
                    ne_scale=1.,te_scale=1.,\
                    ne_shift=0.,te_shift=0.,\
                    Doppler_scale=1.,\
                    show_plot=False)
```
This method modifies the profile with different scaling. 

### reset_profile
`reset_profile()`

Reset the profile to the nominal profile

### q_modify
`q_modify(q_scale,q_shift,shat_scale=1.)`

This method modifies the profile q and shat. 

### q_back_to_nominal
`q_back_to_nominal()`

Reset the profile to the nominal profile

### omega_gaussian_fit_GUI
`omega_gaussian_fit_GUI(root,x,data,rhoref,Lref)`

The GUI one can pull out for determining the `xstar` based on $\omega_{*e}$ profile

### omega_gaussian_fit
`mean_rho,xstar=omega_gaussian_fit(manual=False,fit_type=0)`

The method for determining the `xstar` based on $\omega_{*e}$ profile.

In `manual mode=True`, $mu$ will the peak $\omega_{*e}$. And can set the $\sigma$. And then it will be translated into `xstar`

In `manual mode=False`, Gaussian fit $\omega_{*e}$ will be conducted automatically 

`fit_type=0` is the calculate based on a fit to a Gaussian function

`fit_type=1` is determine the location of $\omega_{*e}(x_l)/\omega_{*e,max}=e^{-1}$. Where $x_l$ the location left of the peak, $x_r$ the location right of the peak, $\omega_{*e,max}$ is the maximum value of the electron diamagnetic frequency $\omega_{*e}$. Then the `xstar=x_r-x_l` with proper normalization. 

### ome_peak_range
`x_peak,x_min,x_max=ome_peak_range(peak_percent=0.01)`

This method calculate the location of $\omega_{*e}$ peak `x_peak` and and bounardy `x_min,x_max` where $omega_{*e}(x_boundary)/omega_{*e,max}=1-peak_percent$


### Rational_surface
`x_list, m_list=Rational_surface(n0)`

Get the rational surfaces list locations `x_list`, and poloidal mode number `m_list` within `x_min,x_max` (see ome_peak_range) for the given toroidal mode number `n0`. 

### Rational_surface_peak_surface
`x_surface_near_peak, m_surface_near_peak=Rational_surface_peak_surface(n0)`

Get the rational surfaces location `x_surface_near_peak`, and poloidal mode number `m_surface_near_peak` that is closest to $\omega_{*e}$ peak for the given toroidal mode number `n0`.

### Rational_surface_top_surfaces
`x_surface_near_peak_list, m_surface_near_peak_list=Rational_surface_top_surfaces(n0,top=1)`

Get the `top` number of rational surfaces locations `x_surface_near_peak_list`, and poloidal mode number `m_surface_near_peak_list` that is closest to $\omega_{*e}$ peak for the given toroidal mode number `n0`. 

### parameter_for_dispersion
`nu,zeff,eta,shat,beta,ky,mu,xstar=parameter_for_dispersion(x0,n)`

Calculate the parameter for SLiM dispersion calculations given the location and toroidal mode number

### Dispersion
`w0=Dispersion(nu,zeff,eta,shat,beta,ky,ModIndex,mu,xstar,manual=False)`

Calculate the growth rate the frequency of MTM using the dispersion relation 

`w0` is normalized to $\omega_{*n}$

```
gamma=np.imag(w0)  #np is numpy library
omega=np.real(w0)
```

## Plotting tools

The plotting script is mostly the script I used for the [Curie (2022)](https://doi.org/10.1063/5.0084842) Physics of Plasma publication 

### plot_parameter
`plot_parameter()`

### Plot_q_scale_rational_surfaces_colored

```
Plot_q_scale_rational_surfaces_colored(peak_percent,\
            q_scale,q_shift,q_uncertainty,n_list,unstable_list,color_list)
```

This plot the 
Example:
```
from SLiM_phys.SLiM_obj import mode_finder

#**********************************************
#**********Start of User block*****************
profile_type= "pfile"          # "ITERDB" "pfile", "profile_e", "profile_both" 
geomfile_type="gfile"          # "gfile"  "GENE_tracor"
outputpath='./../Test_files/'
path='./../Test_files/'
profile_name=path+'p174819.03560'
geomfile_name=path+'g174819.03560'
x0_min=0.93         # beginning of the range in rho_tor
x0_max=0.99         # ending of the range in rho_tor
#************End of User Block*****************
#**********************************************

a=mode_finder(profile_type,profile_name,\
            geomfile_type,geomfile_name,\
            outputpath,path,x0_min,x0_max)

a.Plot_q_scale_rational_surfaces_colored(peak_percent=0.06,\
            q_scale=0.98,q_shift=0.0,q_uncertainty=0.1,\
            n_list=[3,4,5],unstable_list=[3,5],color_list=['orange','green','red'])
```
![Plots show the nominal safety factor profile (blue). The orange curve is the safety factor profile downshifted by 2% The horizontal lines are the rational surfaces with toroidal mode numbers 3 (orange), 4 (green), and 5 (red). The width between the orange vertical lines is constrained by the radial stability boundary. ](https://github.com/maxtcurie/SLiM/blob/main/0SLiM_templet/Output/Plot_q_scale_rational_surfaces_colored.png)

Plots show the nominal safety factor profile (blue). The orange curve is the safety factor profile downshifted by 2% The horizontal lines are the rational surfaces with toroidal mode numbers 3 (orange), 4 (green), and 5 (red). The width between the orange vertical lines is constrained by the radial stability boundary.

### Plot_q_scale_rational_surfaces_colored_obj
under development
```
Plot_q_scale_rational_surfaces_colored_obj(peak_percent,\
            q_scale,q_shift,q_uncertainty,n_list,unstable_list,color_list)
```


### Plot_q_scale_rational_surfaces_red_and_green
```
Plot_q_scale_rational_surfaces_red_and_green(peak_percent,\
            q_scale,q_shift,q_uncertainty,n_list,unstable_list)
```

![ ](https://github.com/maxtcurie/SLiM/blob/main/0SLiM_templet/Output/Plot_q_scale_rational_surfaces_red_and_green.png)

Plots show the nominal safety factor profile (blue). The orange curve is the safety factor profile downshifted by 2% The horizontal lines are the rational surfaces with toroidal mode numbers 3 (red/unstable), 4 (green/stable), and 5 (red/unstable). The width between the orange vertical lines is constrained by the radial stability boundary. The blue highlighted area is the band with $q\pm q_{uncertainty}$

### Plot_ome_q_surface_demo
```
Plot_ome_q_surface_demo(
    peak_percent,\
    n_min,n_max,\
    f_min,f_max,\
    with_doppler=False)
```

![ ](https://github.com/maxtcurie/SLiM/blob/main/0SLiM_templet/Output/Plot_ome_q_surface_demo.png)

The above plot shows unstable MTM predicted by the SLiM model using rational surface alignment: blue highlighted region is the unstable area with location and frequency constrain discussed in Sec. III [Curie (2022)](https://www.researchgate.net/profile/Max-Curie/publication/359905905_A_survey_of_pedestal_magnetic_fluctuations_using_gyrokinetics_and_a_global_reduced_model_for_microtearing_stability/links/62561840cf60536e23593dc8/A-survey-of-pedestal-magnetic-fluctuations-using-gyrokinetics-and-a-global-reduced-model-for-microtearing-stability.pdf). Orange vertical lines are the rational surfaces. The blue
dots are the intersection of between the rational surfaces with the $\omega_{*e}$ curves. The
red curves are $\omega_{*e}$ for the toroidal mode numbers that are unstable, and black are
stable.

### Plot_ome_q_surface_demo_no_box
```
Plot_ome_q_surface_demo_no_box(\
    n_min,n_max,\
    n_unstable,\
    with_doppler=False)
```

![ ](https://github.com/maxtcurie/SLiM/blob/main/0SLiM_templet/Output/Plot_ome_q_surface_demo_no_box.png)

The above plot show similar to `Plot_ome_q_surface_demo`, but without the highlighted box

### Plot_ome_q_surface_frequency_list
```
Plot_ome_q_surface_frequency_list(\
                peak_percent,n_min,n_max,\
                Frequency_list,Frequency_error=0.2,save_imag=False,\
                image_name='./plot.jpg')
```

![ ](https://github.com/maxtcurie/SLiM/blob/main/0SLiM_templet/Output/Plot_ome_q_surface_frequency_list.png)

The above plot show similar to `Plot_ome_q_surface_demo`, but highlighted boxes are frequency bands defined in the `Frequency_list,Frequency_error`

### Plot_ome_q_stability_boundary
```
Plot_ome_q_stability_boundary(peak_percent)
```

![The $\omega_{*e}$ in the plasma frame (blue) and the lab frame (green),
safety factor (red). The radial range where MTM is likely to be unstable (orange).](https://github.com/maxtcurie/SLiM/blob/main/0SLiM_templet/Output/Plot_ome_q_stability_boundary.png)

The figure shows the $\omega_{*e}$ in the plasma frame (blue) and the lab frame (green),
safety factor (red). The radial range where MTM is likely to be unstable (orange).


### Plot_highlight_top_percent_ome
```
Plot_highlight_top_percent_ome( 
    peak_percent,n_min,n_max,f_min,f_max)
```

![ ](https://github.com/maxtcurie/SLiM/blob/main/0SLiM_templet/Output/Plot_highlight_top_percent_ome.png)

The above figure shows the profile of $\omega_{*e}$ along with a shaded region denoting the top 8% of the $\omega_{*e}$.
Rational surfaces in this shaded region can potentially host unstable MTM