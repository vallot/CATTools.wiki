90X Recipe is under construction, this is for initial testings.

samples to process:
https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=237113694

Initial setup
```
cmsrel CMSSW_9_2_14_patch2
cd CMSSW_9_2_14_patch2/src
cmsenv
git-cms-init
git clone https://github.com/vallot/CATTools v90x
scram b -j8
```

