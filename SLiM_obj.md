# SLiM_obj

SLiM_obj contains most of the useful tools that one will need for analysis 

## Initiate

`from SLiM_obj import mode_finder`

`mode_finder_obj=mode_finder(profile_type,profile_name,geomfile_type,geomfile_name,outputpath,inputpath,x0_min,x0_max,zeff_manual=-1,suffix='.dat',mref=2.,Impurity_charge=6.)`

`profile_type=('pfile','ITERDB')`
`geomfile_type=('gfile','GENE_tracor')`
And `profile_name` is profile_name the name of the profile file, directory included.
Similarly, `geomfile_name` is the name of the geometry file, directory included.

## Presetted runs
### 

## Tool
### `set_xstar(xstar)`
Setter for `xstar`

### `find_pedestal(x,p)`
`topped,midped=find_pedestal(x,p)`

### `q_scale_for_alignment(q_at_peak)`
`q_scale_=q_scale_for_alignment(q_at_peak)`

### `inside_freq_band_check(f,freq_min_list,freq_max_list)`
Under development

### `profile_fit(show_plot=False)`
`ne_mid_ped, ne_ped_width, ne_height,ne_edge,te_mid_ped, te_ped_width, te_height,te_edge=profile_fit(show_plot=False)`

### `q_fit(q_order=5,show_plot=False)`
`q_fit(q_order=5,show_plot=False)`


### `modify_profile(show_plot=False)`

```modify_profile(q_scale=1.,q_shift=0.,\
                    shat_scale=1.,\
                    ne_scale=1.,te_scale=1.,\
                    ne_shift=0.,te_shift=0.,\
                    Doppler_scale=1.,\
                    show_plot=False)```

### `reset_profile()`
`reset_profile()`


### `q_modify(q_scale,q_shift,shat_scale=1.)`
`q_modify(q_scale,q_shift,shat_scale=1.)`


### `q_back_to_nominal()`
`q_back_to_nominal()`

### `omega_gaussian_fit_GUI(root,x,data,rhoref,Lref)`
`omega_gaussian_fit_GUI(root,x,data,rhoref,Lref)`

### `omega_gaussian_fit(manual=False,fit_type=0)`
`mean_rho,xstar=omega_gaussian_fit(manual=False,fit_type=0)`


### `ome_peak_range(peak_percent=0.01)`
`x_peak,x_min,x_max=ome_peak_range(peak_percent=0.01)`



### `Rational_surface(n0)`
`x_list, m_list=Rational_surface(n0)`



### `Rational_surface_peak_surface(n0)`
`x_surface_near_peak, m_surface_near_peak=Rational_surface_peak_surface(n0)`

### `Rational_surface_top_surfaces(n0,top=1)`
`x_surface_near_peak_list, m_surface_near_peak_list=Rational_surface_top_surfaces(n0,top=1)`

### `parameter_for_dispersion(x0,n)`
`nu,zeff,eta,shat,beta,ky,mu,xstar=parameter_for_dispersion(x0,n)`


### `Dispersion(nu,zeff,eta,shat,beta,ky,ModIndex,mu,xstar,manual=False)`
`w0=Dispersion(nu,zeff,eta,shat,beta,ky,ModIndex,mu,xstar,manual=False)`

### `plot_parameter()`
`plot_parameter()`

##Plotting

### `Plot_q_scale_rational_surfaces_colored`

```Plot_q_scale_rational_surfaces_colored(peak_percent,\
            q_scale,q_shift,q_uncertainty,n_list,unstable_list,color_list)```

### `Plot_q_scale_rational_surfaces_colored_obj`
```
Plot_q_scale_rational_surfaces_colored_obj(peak_percent,\
            q_scale,q_shift,q_uncertainty,n_list,unstable_list,color_list)
```


### `Plot_q_scale_rational_surfaces_red_and_green`
```
Plot_q_scale_rational_surfaces_red_and_green(self,peak_percent,\
            q_scale,q_shift,q_uncertainty,n_list,unstable_list)
```


### `Plot_ome_q_surface_demo`
```
Plot_ome_q_surface_demo(self,peak_percent,n_min,n_max,f_min,f_max,with_doppler=False)
```


### `Plot_ome_q_surface_demo`
```
Plot_ome_q_surface_demo(self,peak_percent,n_min,n_max,f_min,f_max,with_doppler=False)
```