* Remark for CC7 users
  * Use singularity from cvmfs (/cvmfs/cms.cern.ch/common/cmssw-slc6), and follow recipe
  * Or, use 'SCRAM_ARCH=slc7_amd64_gcc700' and 'CMSSW_10_2_20_UL' for analysis. ([link](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookWhichRelease)) But not validated for cattuple production.

### V8_X_Bleeding_Edge

```
export SCRAM_ARCH=slc6_amd64_gcc700
cmsrel CMSSW_10_2_22
cd CMSSW_10_2_22/src
cmsenv
git cms-addpkg PhysicsTools/PatAlgos
git clone git@github.com:cms-egamma/EgammaPostRecoTools.git  EgammaUser/EgammaPostRecoTools
cd  EgammaUser/EgammaPostRecoTools
git checkout master
cd -
git cms-addpkg EgammaAnalysis/ElectronTools
rm EgammaAnalysis/ElectronTools/data -rf
git clone git@github.com:cms-data/EgammaAnalysis-ElectronTools.git EgammaAnalysis/ElectronTools/data
git clone git@github.com:vallot/CATTools.git
cd CATTools
git checkout cat81x
git submodule init
git submodule update
cd CommonTools/scripts
git remote add for_cat https://github.com/minerva1993/hep-tools.git
git remote update
git checkout -t for_cat/cat_stable

cd ../../..
scram b -j10
cd CATTools/CatProducer/prod
cmsRun PAT2CAT_cfg.py
```
**For production**
```
./submitCrab3.py -n V8_1 -i mcsamples.txt -s
./submitCrab3.py -n V8_1 -i datasamples.txt -s
```
**Features**

* GenTop Modifications
  * Variables for addbjets with selections (addbJets20Had) are added.
  * All additional b jet candidates are saved and you can access them by addbJets().


### V8_1

```
export SCRAM_ARCH=slc6_amd64_gcc700
scram project -n V8_1 CMSSW_10_2_22
cd V8_1/src
cmsenv
git cms-addpkg PhysicsTools/PatAlgos
git clone git@github.com:cms-egamma/EgammaPostRecoTools.git  EgammaUser/EgammaPostRecoTools
cd  EgammaUser/EgammaPostRecoTools
git checkout master
cd -
git cms-addpkg EgammaAnalysis/ElectronTools
rm EgammaAnalysis/ElectronTools/data -rf
git clone git@github.com:cms-data/EgammaAnalysis-ElectronTools.git EgammaAnalysis/ElectronTools/data
git clone git@github.com:vallot/CATTools.git
cd CATTools
#git checkout -b V8_1 V8_1
git checkout -b V8_1_GenTop V8_1_GenTop
git submodule init
git submodule update
cd CommonTools/scripts
git remote add for_cat https://github.com/minerva1993/hep-tools.git
git remote update
git checkout -t for_cat/cat_stable

cd ../../..
scram b -j10
cd CATTools/CatProducer/prod
cmsRun PAT2CAT_cfg.py
```
**For production**
```
./submitCrab3.py -n V8_1 -i mcsamples.txt -s
./submitCrab3.py -n V8_1 -i datasamples.txt -s
```

