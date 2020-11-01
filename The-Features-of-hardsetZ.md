# NuPyCEE

At first, I try to set different *hardsetZ* to test its function.

I set five different *hardsetZ* for five sygma function with the same initial metallicity:

```
#default: imf_type='kroupa',dt=1e6,mgal=1e4,sfr=[1,0,0,...]

s1=s.sygma(iniZ=0.02,hardsetZ=-1)
s2=s.sygma(iniZ=0.02,hardsetZ=-0.5)
s3=s.sygma(iniZ=0.02,hardsetZ=0)
s4=s.sygma(iniZ=0.02,hardsetZ=0.02)
s5=s.sygma(iniZ=0.02,hardsetZ=0.04)
s6=s.sygma(iniZ=0.02,hardsetZ=0.1)
s7=s.sygma(iniZ=0.02,hardsetZ=0.5)
```

