# SLiM_obj

SLiM_obj contains most of the useful tools that one will need for analysis 

## Initiate

`from SLiM_obj import mode_finder

mode_finder_obj=mode_finder(profile_type,profile_name,geomfile_type,geomfile_name,outputpath,inputpath,x0_min,x0_max,zeff_manual=-1,suffix='.dat',mref=2.,Impurity_charge=6.)`

Where profile_type=('pfile','ITERDB')
    geomfile_type=('gfile','GENE_tracor')
And profile_name is profile_name the name of the profile file, directory included.
Similarly, geomfile_name is the name of the geometry file, directory included.
