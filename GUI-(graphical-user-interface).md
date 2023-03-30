# GUI (graphical user interface)

GUI in this package is based on the Tkinter. 

# Written Tutorial
## mode finder GUI
The following is the main GUI 

<img src="https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mode_finder_main.png" width="500">


From the top to the bottom, the boxes are the following
### profile file
<img src="https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mode_finder_main_pfile.png" width="500">

#### "Choose type" choose the type of profile by clicking on the showdown menu 
#### "Browse for Profile file path" browse the path for the profile file path in the local director

Similarly
### geometry file
<img src="https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mode_finder_main_gfile.png" width="500">

#### "Choose type" 
choose the type of geometry profile by clicking on the showdown menu
 
#### "Browse for Profile file path" 
browse the path for the profile file path in the local director

#### "suffix (for GENE_tracer)" 
it is ONLY for the GENE tracer geometry file from the global simulation output. 

Here are some examples: 

`suffix='.dat'` for the GENE geometry output file `GENE_tracer.dat`

`suffix='_1'` for the GENE geometry output file `GENE_tracer_1`

### Output path
#### "Browse for csv file output path" 
<img src="https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mode_finder_main_output.png" width="500">

Choose the path where the csv file generated from the calculation will be stored for further analysis. 

### Running mode selection 
<img src="https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mode_finder_main_run_mode.png" width="500">

#### mode 
##### Rational surface alignment (fast) 

fast mode, take the rational surfaces and calculate the $\omega_{*e}$ at the given location, and calculate the parameter for dispersion calculations, but not conduct the dispersion calculations

##### Glocal Dispersion Calculation
slow mode (global), Dispersion calculation with 1 guess **with** $\omega_{*e}$ global considerations

##### Local Dispersion Calculation
slow mode (local), Dispersion calculation with 1 guess **with** $\omega_{*e}$ global considerations

#### max number of rational surfaces for each n
The number of closest rational surfaces for each toroidal mode number. 

### Other settings
<img src="https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mode_finder_main_other_settings.png" width="500">

##### Omega* top percentage
Set the top percent of the electron diamagnetic frequency $\omega_{*e}$ which specify the radial range near the top of $\omega_{*e}$

##### rho_tor Range
Set the $\rho_{tor}$ range of interest so that the script can determine the mid-pedesal and the spread ($x_*$) of the $\omega_{*e}$ 

##### Frequency Range
The frequency range of interest, the frequency will constrain the mode number. 

##### q
q can be modified with to be $q=q_{scale}*q_0+q_{shift}$, where $q_0$ is the nominal q profile. 

##### Zeff
`Zeff` can be set manually, or set to `-1` to be determined automatically 

##### Impurity_charge
The charge of the impurity for the calculation of the `Zeff`. the default is Carbon (Impurity_charge=6)

##### m_i/m_p
The normalized ion mass (normalized by proton mass), default is Deuterium (m_i/m_p=2)

### Gaussian Fit
For the global running mode, a window of will pop up to get the spread ($x_*$) of the $\omega_{*e}$. 
<img src="https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mode_finder_main_gaussian_fit.png" width="500">

If you are not satisfied with the fit, click the `Enter manually`. Then the window change to the following
<img src="https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mode_finder_main_gaussian_fit_manual_fit.png
" width="500">

The box `current fitting parameter` is the parameter for the fitting shown in the plot 

The box `manual input` is the location where the user can put in the new fit, and click on the plot the manual fit to update the plot

If you are satisfied with the fit, click the `Accept the fit` to enable the button `Save and Continue` and click that button to proceed. 


## Plot_q_modification GUI
<img src="https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mod_q_main.png" width="500">

The setting is very similar to the mode_finder GUI, for more info, please check on [mode-finder-gui](https://github.com/maxtcurie/SLiM/wiki/GUI-(graphical-user-interface)#mode-finder-gui)

Once the settings are entered, press `Run`, and the following window will pop up

<img src="https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mod_q_inter.png" width="500">

This is similar the Gaussian Fit window, for detail, please check [Gaussian Fit](https://github.com/maxtcurie/SLiM/wiki/GUI-(graphical-user-interface)#gaussian-fit)

q can be modified with to be $q=q_{scale}*q_0+q_{shift}$, where $q_0$ is the nominal q profile. 


Detailed reasons for such an exercise can be found in the article [Curie (2022)](https://doi.org/10.1063/5.0084842). Here is a brief explanation: The horizontal lines that the safety factor (q) curve goes through will be considered unstable, and the width of the horizontal lines is determined by the radial with of the top percent of the $\omega_{*e}$. Changed q profile by going through or avoiding set mode numbers will make the mode unstable/stable. 

# Video Tutorial:
#### mode finder GUI: https://youtu.be/R_-ldYNvmhU
[![Tutorial on GUI for mode finder](https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mode_finder.png)](https://youtu.be/R_-ldYNvmhU)

#### plot modified safety factor GUI: https://youtu.be/L01xl_e1bpM

[![Tutorial on GUI for lot modified safety factor](https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mod_q.png)](https://youtu.be/L01xl_e1bpM)
