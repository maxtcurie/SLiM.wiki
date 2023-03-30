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

### Other settings
<img src="https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mode_finder_main_other_settings.png" width="500">

##### Omega* top percentage
Set the 

##### rho_tor Range
##### Frequency Range
##### q
##### Zeff
##### Impurity_charge
##### m_i/m_p

# Video Tutorial:
#### mode finder GUI: https://youtu.be/R_-ldYNvmhU
[![Tutorial on GUI for mode finder](https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mode_finder.png)](https://youtu.be/R_-ldYNvmhU)

#### plot modified safety factor GUI: https://youtu.be/L01xl_e1bpM

[![Tutorial on GUI for lot modified safety factor](https://github.com/maxtcurie/SLiM/blob/main/Documentation/Wikipage/GUI_mod_q.png)](https://youtu.be/L01xl_e1bpM)
