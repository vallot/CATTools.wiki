* Remark for CC7 users
  * Use singularity from cvmfs (/cvmfs/cms.cern.ch/common/cmssw-slc6), and follow recipe
  * Or, use 'SCRAM_ARCH=slc7_amd64_gcc700' and 'CMSSW_10_2_20_UL' for analysis. ([link](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookWhichRelease)) But not validated for cattuple production.

### V10_X_Bleeding_Edge

```
export SCRAM_ARCH=slc6_amd64_gcc700
cmsrel CMSSW_10_2_20
cd CMSSW_10_2_20/src
cmsenv
git cms-addpkg PhysicsTools/PatAlgos
git cms-addpkg RecoMET/METFilters
git clone git@github.com:cms-egamma/EgammaPostRecoTools.git  EgammaUser/EgammaPostRecoTools
cd  EgammaUser/EgammaPostRecoTools
git checkout master
cd -
git cms-addpkg EgammaAnalysis/ElectronTools
rm EgammaAnalysis/ElectronTools/data -rf
git clone git@github.com:cms-data/EgammaAnalysis-ElectronTools.git EgammaAnalysis/ElectronTools/data
git clone git@github.com:vallot/CATTools.git
cd CATTools
git checkout cat10x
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
./submitCrab3.py -n V10_3 -i mcsamples.txt -s
./submitCrab3.py -n V10_3 -i datasamples.txt -s
```
Don't forget to apply different GT for RunA~C (ReReco) and RunD (PromptReco).

**Features**

* GenTop Modifications
  * Variables for addbjets with selections (addbJets20Had) are added.
  * All additional b jet candidates are saved and you can access them by addbJets().


### V10_3

```
export SCRAM_ARCH=slc6_amd64_gcc700
scram project -n V10_3 CMSSW_10_2_20
cd V10_3/src
cmsenv
git cms-addpkg PhysicsTools/PatAlgos
git cms-addpkg RecoMET/METFilters
git clone git@github.com:cms-egamma/EgammaPostRecoTools.git  EgammaUser/EgammaPostRecoTools
cd  EgammaUser/EgammaPostRecoTools
git checkout master
cd -
git cms-addpkg EgammaAnalysis/ElectronTools
rm EgammaAnalysis/ElectronTools/data -rf
git clone git@github.com:cms-data/EgammaAnalysis-ElectronTools.git EgammaAnalysis/ElectronTools/data
git clone git@github.com:vallot/CATTools.git
cd CATTools
#git checkout -b V10_3 V10_3
git checkout -b V10_3_GenTop V10_3_GenTop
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
./submitCrab3.py -n V10_3 -i mcsamples.txt -s
./submitCrab3.py -n V10_3 -i datasamples.txt -s
```
Don't forget to apply different GT for RunA~C (ReReco) and RunD (PromptReco).


### V10_2

```
scram project -n V10_2 CMSSW_10_2_15_patch2
cd V10_2/src
cmsenv
git cms-addpkg PhysicsTools/PatAlgos
git cms-addpkg RecoMET/METFilters
git cms-merge-topic cms-egamma:EgammaPostRecoTools
git cms-addpkg EgammaAnalysis/ElectronTools
rm EgammaAnalysis/ElectronTools/data -rf
git clone git@github.com:cms-egamma/EgammaAnalysis-ElectronTools.git EgammaAnalysis/ElectronTools/data
cd EgammaAnalysis/ElectronTools/data
git checkout ScalesSmearing2018_Dev
cd -
git cms-merge-topic cms-egamma:EgammaPostRecoTools_dev
git clone git@github.com:vallot/CATTools.git
cd CATTools
git checkout -b V10_2 V10_2
git submodule init
git submodule update
cd CommonTools/scripts
git checkout 4257c82b63a2ac274199f3dc79c809409dc0ddfe

cd ../../..
scram b -j10
cd CATTools/CatProducer/prod
cmsRun PAT2CAT_cfg.py
```
**For production**
```
./submitCrab3.py -n V10_2 -i mcsamples.txt -s
./submitCrab3.py -n V10_2 -i datasamples.txt -s
```
Don't forget to apply different GT for RunA~C (ReReco) and RunD (PromptReco).

### V10_1

```
scram project -n V10_1 CMSSW_10_2_12
cd V10_1/src
cmsenv
git cms-addpkg PhysicsTools/PatAlgos
git clone git@github.com:vallot/CATTools.git
cd CATTools
git checkout cat10x
git submodule init
git submodule update
cd CommonTools/scripts
git checkout master

cd ../../..
scram b -j10
cd CATTools/CatProducer/prod
cmsRun PAT2CAT_cfg.py
```
**For production**
```
./submitCrab3.py -n V10_1 -i mcsamples.txt -s
./submitCrab3.py -n V10_1 -i datasamples.txt -s
```
Don't forget to apply different GT for RunA~C (ReReco) and RunD (PromptReco).

**Features**
* Moriond19 recipe (SF, ID, JEC, JER)

### V10_0

```
cmsrel CMSSW_10_2_11
cd CMSSW_10_2_11/src
cmsenv
git cms-addpkg PhysicsTools/PatAlgos
git clone git@github.com:vallot/CATTools.git
cd CATTools
git checkout cat10x
git submodule init
git submodule update
cd CommonTools/scripts
git checkout master

cd ../../..
scram b -j10
cd CATTools/CatProducer/prod
cmsRun PAT2CAT_cfg.py
```
**For production**
```
./submitCrab3.py -n V10_0 -i mcsamples.txt -s
./submitCrab3.py -n V10_0 -i datasamples.txt -s
```
Don't forget to apply different GT for RunA~C (ReReco) and RunD (PromptReco).