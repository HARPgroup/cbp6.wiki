For both scenario CFBASE30Y20180615 and CBASE1808L55CY55R45P50R45P50Y -- successfully generated land use files for segments (N51045, N51071, H51045, N51121, N51161, N51023, H51023)
It failed to generate files for (H51071, H51121, H51161) -- I know this because there are no hourly or annual averages printed to the command line.  After a bit of investigation, this is because the land use wdms for H51071, H51121, and H51161 don't exist for either scenario -- is this an issue?  In the meantime I'll update the script to break and print something like "ERROR: land use wdm does not exist" for when this issue is encountered in the future.

example code:
```
source('~/openmi-om/R/utils/fn.land.use.wdm.export.all.R')
land.use.wdm.export.all('N51045','/opt/model/p6/p6_gb604','CFBASE30Y20180615', '1984', '2014')
source('~/openmi-om/R/utils/fn.land.use.eos.all.R')
land.use.eos.all('N51045', '/opt/model/p6/p6_gb604', 'CFBASE30Y20180615', '/opt/model/p6/p6_gb604/out/land/CFBASE30Y20180615/eos')
```