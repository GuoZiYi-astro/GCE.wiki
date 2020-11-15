# NuPyCEE
At first, I try to set different *hardsetZ* to test its function in NuPyCEE with the kroupa imf.

I set some different *hardsetZ*, but it seems that there's nothing different with the different *hardsetZ*.

![N1_hardsetZ_allTotmasses](images/N1_hardsetZ_allTotmasses.png)

This figure shows how the *totmasses* from all sources changing with time for different *hardsetZ*, and it seems that there's nothing different.

This *totmasses* is either gas or star mass as fraction of total mass.

![N1_hardsetZ_all_metallicity.png](images/N1_hardsetZ_all_metallicity.png)

This is the metallicity from all sources, it seems that there's nothing different.

![N1_hardseetZ_all_spectro](images/N1_hardsetZ_all_spectro.png)

![N1_hardsetZ_default_hardsetZ_totmasses](images/N1_hardsetZ_default_hardsetZ_totmasses.png)

This is the result of default *hardsetZ*. The default *hardsetZ* is -1

# NuPyCEE.xu

Then I test the result in the NuPyCEE.xu.

## kroupa

First test the *hardsetZ* in kroupa type IMF.

![N2_kroupa_hardsetZ_all_totmasses](images/N2_kroupa_all_totmasses.png)

This figure is the *totmasses* from all sources.

![N2_kroupa_hardsetZ_massive_totmasses](images/N2_hardsetZ_kroupa_massiveTotmasses.png)

This figure is the *totmasses* from the massive stars.

![N2_kroupa_hardsetZ_agb_totmasses](images/N2_hardsetZ_kroupa_agb_totmasses.png)

This figure is the *totmasses* from the asymptotic giant branch.

![N2_hardsetZ_kroupa_sn1a_totmasses](images/N2_hardsetZ_kroupa_sn1a_totmasses.png)

This figure is the *totmasses* frim the supernovae Ia. 

![N2_hardsetZ_kroupa_all_spectro_O_Fe](images/N2_hardsetZ_kroupa_all_spectro_O_Fe.png)

This figure is the [O/Fe] from all sources.

These figures are kind of strange for that there's a very different line for hardsetZ=0, so I set another series of *hardsetZ* without hardsetZ=0 to show more details for the results from other *hardsetZ*.

![N2_kroupa_hardsetZ_all_totmasses_2](images/N2_kroupa_all_totmasses_2.png)

This figure seems to be composed of two lines. I test it and find that the green line (hardsetZ=0.01) is the different one with others. In the other figures, this line is also different with others. 

In a word, only for hardsetZ=0 and hardsetZ=0.01, the lines are not similar with others. And the others are similar with each other.

## galimf

Then I test the different *hardsetZ* for galimf.

![galimf all totmasses](images/N2_hardsetZ_galimf_all_totmasses.jpg)

This is the *totmasses* from all sources.

![galimf agb totmasses](images/N2_hardsetZ_galimf_agb_totmasses.jpg)

This is the *totmasses* from agb.

![galimf massive totmasses](images/N2_hardsetZ_galimf_massive_totmasses.jpg)

This is the *totmasses* from massive stars.

![galimf sn1a totmasses](images/N2_hardsetZ_galimf_sn1a_totmasses.jpg)

This is the *totmasses* from sn1a.

![galimf all spectro](images/N2_hardsetZ_galimf_all_spectro.jpg)

This is the *spectro* from all sources.

![galimf all metallicity](images/N2_hardsetZ_galimf_all_metallicity.jpg)

This is the *metallicity* from all sources.

![galimf all mass C](images/N2_hardsetZ_galimf_all_mass_C.jpg)

This is the mass of C from all sources.

![galimf default](images/N2_hardsetZ_galimf_default_totmasses.jpg)

This is the figure with default *hardsetZ*. 


