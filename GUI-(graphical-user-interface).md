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

## Plot_q_modification GUI
<img src="https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mod_q_main.png" width="500">

The setting is very similar to the mode_finder GUI, for more info, please check on [mode-finder-gui](https://github.com/maxtcurie/SLiM/wiki/GUI-(graphical-user-interface)#mode-finder-gui)


<img src="https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mod_q_inter.png" width="500">

# Video Tutorial:
#### mode finder GUI: https://youtu.be/R_-ldYNvmhU
[![Tutorial on GUI for mode finder](https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mode_finder.png)](https://youtu.be/R_-ldYNvmhU)

#### plot modified safety factor GUI: https://youtu.be/L01xl_e1bpM

[![Tutorial on GUI for lot modified safety factor](https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mod_q.png)](https://youtu.be/L01xl_e1bpM)
