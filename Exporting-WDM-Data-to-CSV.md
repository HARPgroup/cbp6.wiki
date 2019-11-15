## Exporting Land Segment runoff per acre values into a single CSV for one land segment.

**example code on p6:**
```
source('~/openmi-om/R/utils/fn.land.use.wdm.export.all.R')
land.use.wdm.export.all('N51045','/opt/model/p6/p6_gb604','CFBASE30Y20180615', '1984', '2014')
source('~/openmi-om/R/utils/fn.land.use.eos.all.R')
land.use.eos.all('N51045', '/opt/model/p6/p6_gb604', 'CFBASE30Y20180615', '/opt/model/p6/p6_gb604/out/land/CFBASE30Y20180615/eos')
```

**example code on p532c:**
```
# go to dir containing R code
cd /var/www/R/
# Enter R
R
source('./openmi-om/R/utils/fn.land.use.wdm.export.all.R')

land.use.wdm.export.all("A51035", "/opt/model/p53/p532c-sova", "p532cal_062211", '1984', '2005')  

source('./openmi-om/R/utils/fn.land.use.eos.all.R')

land.use.eos.all('A51035', '/opt/model/p53/p532c-sova', 'p532cal_062211', '/opt/model/p53/p532c-sova/out/land/p532cal_062211/eos')


```