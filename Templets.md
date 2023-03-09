# mode_finder

```
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import sys as sys

from SLiM_obj import mode_finder 

#**********************************************
#**********Start of User block*****************
n_list       =[3,4,5]   #list of toroidal mode numbers
unstable_list=[1,0,1]   #list of wheather the mode number has the unstable MTM
color_list   =['orange','green','red']#list of color for the mode number
q_scale=0.98
q_shift=0.

profile_type= "pfile"          # "ITERDB" "pfile", "profile_e", "profile_both" 
geomfile_type="gfile"          # "gfile"  "GENE_tracor"
outputpath='./Test_files/'
path='./Test_files/'
profile_name=path+'p174819.03560'
geomfile_name=path+'g174819.03560'

suffix='.dat'
x0_min=0.93         # beginning of the range in rho_tor
x0_max=0.99         # ending of the range in rho_tor
peak_percent=0.01
order=10            # order of polynomial for q profile fit 

marker_size=5
font_size=15
q_uncertainty=0.1
mref=2.
profile_uncertainty=0.2
doppler_uncertainty=0.5
#************End of User Block*****************
#**********************************************

a=mode_finder(profile_type,profile_name,\
            geomfile_type,geomfile_name,\
            outputpath,path,x0_min,x0_max)

ne=a.ne
R=a.x
quant=a.ky
plt.clf()
plt.plot(R,ne/np.max(abs(ne)))
plt.plot(R,quant/np.max(abs(quant)))
plt.show()

```

# File IO

```
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import sys as sys

from file_IO_obj import file_IO_obj

#**********************************************
#**********Start of User block*****************
profile_type= "pfile"          # "ITERDB" "pfile", "profile_e", "profile_both" 
geomfile_type="gfile"          # "gfile"  "GENE_tracor"
outputpath='./Documentation/Benchmark/CGYRO_benchmark/NSTX139034/Profile/'
inputpath='./Documentation/Benchmark/CGYRO_benchmark/NSTX139034/Profile/'
profile_name=inputpath+'p139034.00610'
geomfile_name=inputpath+'g139034.00610'
plot_profile=False
plot_geofile=False
#************End of User Block*****************
#**********************************************

a=file_IO_obj(profile_type,profile_name,\
                geomfile_type,geomfile_name)

ne0=a.ne.copy()
te0=a.te.copy()
q0=a.q.copy()
x0=a.x.copy()


a.modify_profile(q_scale=0.951624898,q_shift=0.,\
                shat_scale=1.0,\
                ne_scale=0.8,te_scale=1.15,\
                ne_shift=0.,te_shift=0.,\
                Doppler_scale=1.,\
                show_plot=True)

a.output_profile("pfile",profile_name+'_mod2',shot_num=174819,time_str='3560')

a.output_geofile("gfile",geomfile_name+'_mod2')


#b=file_IO_obj("pfile",profile_name+'_mod',\
#                "gfile",geomfile_name+'_mod')


if plot_profile==True:
    plt.clf()
    plt.plot(x0,ne0,alpha=0.7,label='original')
    #plt.plot(a.rhot,a.ne,alpha=0.7,label='modfied')
    plt.plot(b.rhot,b.ne,alpha=0.7,label='modfied')
    plt.xlabel('rhot')
    plt.ylabel('ne(/m^3)')
    plt.legend()
    plt.show()
    
    plt.clf()
    plt.plot(x0,te0,alpha=0.7,label='original')
    #plt.plot(a.rhot,a.te,alpha=0.7,label='modfied')
    plt.plot(b.rhot,b.te,alpha=0.7,label='modfied')
    plt.xlabel('rhot')
    plt.ylabel('Te(eV)')
    plt.legend()
    plt.show()

if plot_geofile==True:
    plt.clf()
    plt.plot(x0,q0,alpha=0.7,label='original')
    plt.plot(b.rhot,b.q,alpha=0.7,label='modfied')
    plt.legend()
    plt.show()
```
