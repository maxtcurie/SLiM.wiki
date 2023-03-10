# Dispersion
`w0=Dispersion(nu,zeff,eta,shat,beta,ky,mu,xstar,Run_mode)`

`Dispersion` return growth rate $\gamma$ and frequency $\omega$: $w0=\omega+i\gamma$. 

`nu,zeff,eta,shat,beta,ky,mu,xstar` are the parameters for the dispersion calculations 

## Detailed definition of the parameters
`nu,zeff,eta,shat,beta,ky,mu,xstar`

## Run_mode
`Run_mode` range from 1 to 6

* `mode1`: fast mode, take the rational surfaces and calculate the $\omega_{*e}$ at the given location, and calculate the parameter for dispersion calculations, but not conducting the dispersion calculations
* `mode2`: slow mode(global), Dispersion calculation with 1 guess **with** $\omega_{*e}$ global considerations
* `mode3`: slow mode(local), Dispersion calculation with 1 guess **without** $\omega_{*e}$ global considerations
* `mode4`: slow mode manual(global), similar mode2, but with manual guesses input
* `mode5`: slow slow mode(global), similar mode2, but with much more guesses
* `mode6`: NN mode (global), 2 neural network training (stability classifier, and frequency NN) based on mode2 calculations 97% accuracy  

Further theoretical detail can be found in 

J.L. Larakers,  M. Curie, D. R. Hatch, R. D. Hazeltine, and S. M.Mahajan, 2021) "Global Theory of Microtearing Modes in the Tokamak Pedestal" 
[https://doi.org/10.1103/PhysRevLett.126.225001](https://doi.org/10.1103/PhysRevLett.126.225001)

# Dispersion_list

`w0_list=Dispersion_list(para_list,Run_mode)`

`Run_mode` definition if the same as `Dispersion`

`para_list = [para1,para2,...]`

Where `para1=[nu,zeff,eta,shat,beta,ky,mu,xstar]`

