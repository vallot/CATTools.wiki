Welcome to the CATTools wiki!

CATTools is an analysis framework for the CMS experiment.

* How to start new production A-Z [CatProduction](https://github.com/vallot/CATTools/wiki/CatProduction)
  * Summary of production campaigns [CatProduction campaigns](https://github.com/vallot/CATTools/wiki/CatProduction-campaigns)
* How to do [Lumi-Block-Selections](https://github.com/vallot/CATTools/wiki/Lumi-Block-Selections)
* How to do [PileUp-ReWeighting](https://github.com/vallot/CATTools/wiki/PileUp-ReWeighting)

### Using the v804 production
```
cmsrel CMSSW_8_0_25
cd CMSSW_8_0_25/src
cmsenv
git-cms-init
git clone https://github.com/vallot/CATTools
scram b -j20
catGetDatasetInfo v8-0-4
```