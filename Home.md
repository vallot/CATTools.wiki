Welcome to the CATTools wiki!

CATTools is an analysis framework for the CMS experiment.
* Sample information: [Spreadsheets](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=714231089)

* For the new sample production [CatProduction](https://github.com/vallot/CATTools/wiki/CatProduction)
  * Summary of production campaigns [80X](https://github.com/vallot/CATTools/wiki/Campaigns-80X) [76X](https://github.com/vallot/CATTools/wiki/Campaigns-76X) [74X](https://github.com/vallot/CATTools/wiki/Campaigns-74X)
  * Detailed descriptions (with top quark analysis specific information) [CATToolsTopAnalysis](https://twiki.cern.ch/twiki/bin/view/CMS/CATToolsTopAnalysis)
* How to do [Lumi-Block-Selections](https://github.com/vallot/CATTools/wiki/Lumi-Block-Selections)
* How to do [PileUp-ReWeighting](https://github.com/vallot/CATTools/wiki/PileUp-ReWeighting)

The sample information are retrieved in JSON format when you run "catGetDatasetInfo" command.
`CATTools/CatAnalyzer/data/dataset/dataset.json` includes all information.

### How to set up and use v806

```
cmsrel CMSSW_8_0_26_patch1
cd CMSSW_8_0_26_patch1/src
cmsenv

git clone https://github.com/vallot/CATTools
cd CATTools
git submodule init
git submodule update
cd CommonTools/scripts
git checkout master
git pull
cd ../../..

scram b -j20
catGetDatasetInfo v8-0-6
```