This is a summary list of the parameters in the NuPyCEE

# SYGMA

## Input Parameters

 parameter | options | function | default | remarks
 ------ | --------- | :-------- | :-------- | :--------
iolevel | init | specifies the amount of output for testing purposes(up to 3) | 0 | 
mgal | float | the initial mass of gas in the simulation, the unit is Msun | 1.6e11 | 
dt | float | if there is an active special_timesteps: <br>this is the duration of first timestep.<br> if there is an inactive special_timestep: <br>this is the duration for each timestep | 1.0e6 | if the special_timesteps>0, this is the duration of the first timestep;if not, this means the duration of each timestep. 
special_timesteps | integer | number of special timesteps, if it>0, it is activated, and use a logarithm timestep scheme which increases the duration of timesteps thourghout the simulation | 30 | I cannot understand what the code means, but when the special_timesteps<=0, there's no special_timesteps in the step; vice, versa. <br>And more definition of this parameter is in section 3 c [sygma_teaching_first_steps](https://github.com/GuoziYi-astro/GCE/blob/ziyi/sygma_teaching_first_steps.ipynb"first steps") 
hardsetZ | float |   | make sure that the metallicity<br> of peculiar yields is actually<br> Z=0 | HardsetZ only for the teaching notebook and it should not be used!
imf_type | 'salpeter'<br>'chabrier'<br>'kroupa'<br>'alphaimf'<br>'lognoral' | 'alphaimf' creates a custom IMF with a single power-law covering imf_bdys, user can set the alpha; 'lobnormal' creates an IMF of the form exp[1/(2 * 1^2) log[x / charMass]^2 | 'kroupa' | 
imf_bdys | list | set the upper and lower limits of the stars of the SSP (or IMF) | [0.1,100] | 
iniZ | 0.0<br>0.0001<br>0.001<br>0.006<br>0.01<br>0.02 | set the initial metallicity of the gas | 0.02 | iniZ=-1.0 means use non-default yield tables {what will happen?} [test result of iniZ=-1.0](https://github.com/GuoZiYi-astro/GCE/blob/ziyi/iniZ%3D-1.0.ipynb "test result")
table | string | path point the stellar yield tables. In the table, they plot the yield of different mass stars in different metallicity |  'yield_tables/agb_and_<br>massive_stars_nugrid_<br>MESAonly_fryer12delay.txt' | 
sn1a_on | boolean(True or False) | set if include the contribute of supernova Ia | True | 
iniabu_table | string | path point the table of initial isotopes' abundances in mass fraction | 'yield_tables/iniabu/<br>iniab2.0E-02GN93.ppn' | 
pop3_table | string | path point the table of pop3 stars' yield | 'yield_tables/popIII_<br>heger10.txt' | This parameter isn't shown in the note
transitionmass | float | the transition mass of AGB to massive stars. | 8.0 | 
tend | float | the total duration of the simulation | 13e9 | 
ns_merger_on | boolean | set if include the contribute of the neutron star mergers | False | 
nsmerger_table | string | path point the table of neutron star mergers' yield | 'yield_tables/r_process_<br>rosswog_2014.txt' | 
alphaimf | float | set the index of alpha IMF, dN/dM = constant * M^{-alphaimf} | 2.35 | 
sn1a_rate | 'power_law'<br>'gauss'<br>'exp'<br>'maoz' | set the function of calculate the SN Ia rate | 'power-law' | 
stellar_param_on | boolean | set if reads in additional stellar parameter given in table stellar_param_table | 'True' for SYGMA,<br> 'False' for OMEGA |  (First steps with SYGMA)
dt_split_info | numpy array | set the dt as piecewise functions <br> example: dt_split_info=[[1e6,40e6],[1e8,13e9]] <br> means that in 0-40Myr dt=1Myr, in 40Myr-113Gyr dt=100Myr | [] | "split" is unlimited, but the array must be in chronological order
imf_yields_range | list | the range of the stars that contribute to stellar ejecta | [1,30] | I have some questions about this parameter
imf_bdys_pop3 | list | the mass limit of pop III stars | [0.1,100] | 
imf_yields_range_pop3 | list | the mass range of the Pop III stars contribute to the ejecta | [10,30] | from Heger et al. (2010) 
imf_pop3_char_mass | float | the characteristic mass in a log normal IMF distribution | 40.0 | what is the 'characteristic mass'?
high_mass_extropolation | 'copy' <br> 'scale' <br> 'extrapolate' | this is the parameter to define how to caculate the yield of stars more massive than most massive stars in the yield tables. <br> copy --- This will apply the yields of the most massive model to all more massive stars. <br> scale --- This will scale the yields of the most massive model using the relation between the total ejected mass and the initial stellar mass, and the relation is from the interpolation of the two most massive models. <br> extrapolate --- This will extrapolate the coefficients taken from the interpolation of the two most massive models | 'copy' | what is the different between 'scale' and 'extrapolate' ?
Z_trans | float | the deviding line between population III and population II | -1 (not active) |
sn1a_energy | float | the energy ejected by single SNIa event | 1e51 | units is erg
f_binary | float | binary fraction for massive stars, this is also the total number of neutron star mergers in a simple stellar population | 1.0 |
f_merger | float | fraction of neutron star mergers in massive binary systems in a SSP | 0.0008 |
beta_pow | float | if the SN Ia rate is power law to t, this define the slope: <br> R = constant * t^-beta_pow | -1.0 | 
gauss_dtd | list | the first number is to define the characteristic time, also the gaussian center ; the second number is to define the width of the distribution | [3.3e9,6.6e8] | I'm not very sure this is used to define what gauss, but the unit is yrs 
exp_dtd | float | this is the charateristic delay time for the e-folding DTD |  | no default value! need test
nb_1a_per_m | float | the rate of the SNe Ia in a single stellar population | 1e-3 | 
direct_norm_1a | float | normalization coefficient for SN Ia rate integral | deactived | when this function is used, it will replace the nb_1a_per_m
exclude_masses | list | the mass list that need to be exclude from the simulation | [] | 
sn1a_table | string | the yield table for SNe Ia | 'yield_table/r_process_rosswog_2014.txt' | reference: Rosswog et al. 2013 
yield_tables_dir | string | the custom directory that includes yields, and this will invalidate the default yield table | '' | 
yield_terp | 'None' <br> 'lin' <br> 'wiersma' | 'None' means no yield interpolation of total ejecta; <br> 'lin' means simple linear yield interpolation; <br> 'wiersma' is an interpolation method use net yields. If the netyields_on is True, this will give net yields; if the netyields_on is False, model will calculates net yields from given x0 in yield table | 'lin' | 
 



  



## Plot parameters

* plot_totmasses()

  Parameters:

  + mass: string, 'gas' means the mass of the gas in ISM, 'stars' menas the mass of stars, and the default is 'gas'.

  + norm: string, 'no' means do not normalize, 'ini' means to plot the fraction of the ejected mass to the initial total mass, 'current' means the ejected gas is seemed to be one and we can compare the fraction of gas from different sources to the current gas, default is 'no'.

  + source: string, 'all' means the gas source is from all types of stars, 'agb' means the source is only AGB stars, 'sn1a' means the source is only SN1a, and 'massive' means that the source is only massive stars, and default is 'all'.

  + log: boolean.  



# OMEGA

## Input Parameters

 parameter  |  options  |  function | default | remarks
------ | --------- | :-------- | :-------- | :-------
in_out_control | boolean | True: choose the open box;False:default, choose the close box | False | 
SF_law | boolean | True: choose the SF model | False | 
DM_evolution | boolean | True: choose the MA model | False | 
iniZ | 0.0<br>0.0001<br>0.001<br>0.006<br>0.01<br>0.02 | set the initial metallicity of the gas | 0.02 | iniZ=-1.0 means use non-default yield tables {what will happen?} [test result of iniZ=-1.0](https://github.com/GuoZiYi-astro/GCE/blob/ziyi/iniZ%3D-1.0.ipynb "test result")
galaxy | 'milky_way'<br>'milky_way_cte'<br>'sculptor'<br>'carina'<br>'fornax'<br>'none' | this is the name of the target galaxy. This option will set the star formation history, stellar mass, and total mass. 'none' means the user can set the parameters by theirself. | 'none' | 'milky_way_cte' means use the MW's total mass and stellar mass, but with a constant star formation history.
Z_trans | float | the deviding line between population III and population II | -1 | 
table | string | path point the stellar yield tables. In the table, they plot the yield of different mass stars in different metallicity |  'yield_tables/<br>agb_and_<br>massive_stars_<br>nugrid_MESAonly_<br>fryer12delay.txt' | 
sfe | float | set the star formation efficiency present in the Kennicutt-Schmidt law | 0.1 | only used in the SF_law and DM_evolution modes.
DM_evolution | boolean | using the Kennicutt-Schmidt star formation law, it assumes that the mass loading factor is influenced by the mass | False | 
mass_loading | float | set the ratio between the outflow rate and the star formation rate | 1 | 
nb_1a_per_m | float | the rate of the SNe Ia in a single stellar population | 1e-3 | 
special_timesteps | integer | Number of special timesteps. If it>0, it is activated, and use a logarithm timestep scheme which increases the duration of timesteps thourghout the simulation. | 30 | I cannot understand what the code means, but when the special_timesteps<=0, there's no special_timesteps in the step; vice, versa. <br>And more definition of this parameter is in section 3 c [sygma_teaching_first_steps](https://github.com/GuoziYi-astro/GCE/blob/ziyi/sygma_teaching_first_steps.ipynb"first steps") 



## Plot parameters

* plot_mass()

  In this function

  Parameters:

  +  
