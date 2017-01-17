Welcome to the CATTools wiki!

* How to do [Lumi-Block-Selections](https://github.com/vallot/CATTools/wiki/Lumi-Block-Selections)
* How to do [PileUp-ReWeighting](https://github.com/vallot/CATTools/wiki/PileUp-ReWeighting)
* How to start new production A-Z [CatProduction](https://github.com/vallot/CATTools/wiki/CatProduction)

### 2017 January v8-0-4
Production detailed settings can be found in [twiki](https://twiki.cern.ch/twiki/bin/view/CMS/CATToolsTopAnalysis)

Full sample information can be found in the [google spreadsheet](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=1689385956)

* Modification to run 76X samples: disable FatJets by commenting out CATTools/CatProducer/python/producers/fatjetProducer_cfi.py

```bash
source /cvmfs/cms.cern.ch/crab3/crab.sh 

cmsrel CMSSW_8_0_25
cd CMSSW_8_0_25/src/
cmsenv
git-cms-init
git checkout -b cat80x

git-cms-addpkg RecoEgamma/ElectronIdentification
git-cms-addpkg EgammaAnalysis/ElectronTools

git-cms-merge-topic -u jhgoh:PseudoTop-TOPLHCWG2016-from8024p1
git-cms-merge-topic -u cms-met:fromCMSSW_8_0_20_postICHEPfilter
git cms-merge-topic -u ikrav:egm_id_80X_v3
git cms-merge-topic -u ikrav:egm_id_80X_v3_photons
git cms-merge-topic -u shervin86:Moriond2017_JEC_energyScales
git cms-merge-topic -u Sam-Harper:HEEPV70VID_8010_ReducedCheckout
git cms-merge-topic -u Sam-Harper:PackedCandNoPuppi
git cms-merge-topic -u mverzett:DeepFlavour-from-CMSSW_8_0_21

git clone -b egm_id_80X_v1 https://github.com/ikrav/RecoEgamma-ElectronIdentification.git data1 
git clone -b  egm_id_80X_v1 https://github.com/ikrav/RecoEgamma-PhotonIdentification.git data2
git clone git@github.com:cms-data/RecoEgamma-ElectronIdentification data3

rsync -avz data1/* RecoEgamma/ElectronIdentification/data/
rsync -avz data2/* RecoEgamma/ElectronIdentification/data/
rsync -avz data3/* RecoEgamma/PhotonIdentification/data/

cd EgammaAnalysis/ElectronTools/data/
git clone git@github.com:ECALELFS/ScalesSmearings
cd -

mkdir RecoBTag/DeepFlavour/data
wget http://home.fnal.gov/~verzetti//DeepFlavour/training/DeepFlavourNoSL.json -O  RecoBTag/DeepFlavour/data/DeepFlavourNoSL.json

rm -rf data1 data2 data3

#CATTOOLS
cd $CMSSW_BASE/src
git clone https://github.com/vallot/CATTools.git
cd CATTools
git submodule init
git submodule update
#git checkout -b prod v8-0-4 # We do not have the tag for this

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20

###### (Optional) The following is for CATTuple Production. 
cd $CMSSW_BASE/src/CATTools/CatProducer
scram b runtests

cd $CMSSW_BASE/src/CATTools/CatProducer/prod

python -i submitCrab3.py -n v8-0-3 -s
## or, submitCrabFromJSON.py v8-0-3
## or, submitCrabFromJSON.py ../../CatAnalyzer/data/dataset/dataset.json v8-0-3

```

### 2016 December v8-0-3
Production detailed settings can be found in [twiki](https://twiki.cern.ch/twiki/bin/view/CMS/CATToolsTopAnalysis)

Full sample information can be found in the [google spreadsheet](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=1456963899)

* Modification to run 76X samples: disable FatJets by commenting out CATTools/CatProducer/python/producers/fatjetProducer_cfi.py

```bash
source /cvmfs/cms.cern.ch/crab3/crab.sh 

cmsrel CMSSW_8_0_20
cd CMSSW_8_0_20/src
cmsenv
git cms-init -q

#CMSSW
git checkout -b cat80x
git cms-merge-topic vallot:cat80x
cd EgammaAnalysis/ElectronTools/data
git clone -b ICHEP2016_v2 https://github.com/ECALELFS/ScalesSmearings.git

git clone -n https://github.com/ikrav/RecoEgamma-ElectronIdentification.git tempEGMData
cd tempEGMData
git checkout egm_id_80X_v1
mv Spring16* $CMSSW_BASE/src/RecoEgamma/ElectronIdentification/data/
cd ..
rm -rf tempEGMData

#CATTOOLS
cd $CMSSW_BASE/src
git clone https://github.com/vallot/CATTools.git
cd CATTools
git submodule init
git submodule update
git checkout -b prod v8-0-3p1

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20

###### (Optional) Below is for CATtuple Production. 
cd $CMSSW_BASE/src/CATTools/CatProducer
scram b runtests

cd $CMSSW_BASE/src/CATTools/CatProducer/prod

source /cvmfs/cms.cern.ch/crab3/crab.sh 
python -i submitCrab3.py -n v8-0-3 -s
## or, submitCrabFromJSON.py v8-0-3
## or, submitCrabFromJSON.py ../../CatAnalyzer/data/dataset/dataset.json v8-0-3

```

### 2016 November v8-0-2

Production settings can be found in  [catDefinitions_cfi](https://github.com/vallot/CATTools/blob/v8-0-2/CatProducer/python/catDefinitions_cfi.py)

Full sample information can be found in the google spreadsheet
 * [Google Spreadsheet for v8-0-2](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=1895591332)

```bash

cmsrel CMSSW_8_0_12
cd CMSSW_8_0_12/src
cmsenv
git cms-init -q

#CMSSW
git checkout -b cat80x
git cms-merge-topic vallot:v8-0-2
cd EgammaAnalysis/ElectronTools/data
git clone -b ICHEP2016_v2 https://github.com/ECALELFS/ScalesSmearings.git

#CATTOOLS
cd $CMSSW_BASE/src
git clone https://github.com/vallot/CATTools.git
cd CATTools
git submodule init
git submodule update
git checkout -b prod v8-0-2

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20

cd $CMSSW_BASE/src/CATTools/CatProducer
scram b runtests

###### (Optional) Below is for CATtuple Production. 
cd $CMSSW_BASE/src/CATTools/CatProducer/prod

source /cvmfs/cms.cern.ch/crab3/crab.sh 
python -i submitCrab3.py -n v8-0-2 -s

```

### 2016 August v8-0-1

Production settings can be found in  [catDefinitions_cfi](https://github.com/vallot/CATTools/blob/v8-0-1/CatProducer/python/catDefinitions_cfi.py)

Full sample information can be found in the google spreadsheet
 * [Google Spreadsheet for v8-0-1](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=1981960528)

```bash

cmsrel CMSSW_8_0_12
cd CMSSW_8_0_12/src
cmsenv
git-cms-init
git checkout -b cat80x
git-cms-merge-topic vallot:cat801
cd EgammaAnalysis/ElectronTools/data
git clone -b ICHEP2016_v2 https://github.com/ECALELFS/ScalesSmearings.git

cd $CMSSW_BASE/src
git clone https://github.com/vallot/CATTools.git
cd CATTools
git submodule init
git submodule update
git checkout -b prod v8-0-1

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20

cd $CMSSW_BASE/src/CATTools/CatProducer
scram b runtests

###### (Optional) Below is for CATtuple Production. 
cd $CMSSW_BASE/src/CATTools/CatProducer/prod

source /cvmfs/cms.cern.ch/crab3/crab.sh 
python -i submitCrab3.py -n v8-0-1 -s

```

### 2016 July v8-0-0

Production settings can be found in  [catDefinitions_cfi](https://github.com/vallot/CATTools/blob/v8-0-1/CatProducer/python/catDefinitions_cfi.py)

Full sample information can be found in the google spreadsheet
 * [Google Spreadsheet for v8-0-0](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=1203220026)

```bash

cmsrel CMSSW_8_0_12
cd CMSSW_8_0_12/src
cmsenv
git-cms-init
git checkout -b cat80x
git-cms-merge-topic vallot:cat80x

git clone https://github.com/vallot/CATTools.git
cd CATTools
git submodule init
git submodule update
git checkout -b prod v8-0-0

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20

cd $CMSSW_BASE/src/CATTools/CatProducer
scram b runtests

cd $CMSSW_BASE/src/CATTools/CatProducer/prod

submitCrab3.py -n v8-0-0 -s

```

### 2016 June v7-6-6

Production settings can be found in  [catDefinitions_cfi](https://github.com/vallot/CATTools/blob/v7-6-6/CatProducer/python/catDefinitions_cfi.py)


Full sample information can be found in the google spreadsheet
 * [Google Spreadsheet for v7-6-6](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=183143795)
```bash

scram p -n cattools CMSSW CMSSW_7_6_3_patch2
cd cattools/src
cmsenv
git cms-merge-topic vallot:cat76x
git clone https://github.com/vallot/CATTools.git
cd CATTools
git submodule init
git submodule update
git checkout -b prod v7-6-6

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20
cd $SRT_CMSSW_BASE_SCRAMRTDEL/src/CATTools/CatProducer/prod

catGetDatasetInfo v7-6-6
submitCrab3.py -n v7-6-6 -s

```

### 2016 March v7-6-5

Production settings can be found in  [catDefinitions_cfi](https://github.com/vallot/CATTools/blob/v7-6-4/CatProducer/python/catDefinitions_cfi.py)


Full sample information can be found in the google spreadsheet
 * [Google Spreadsheet for v7-6-5](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=773772766)
```bash

scram p -n cattools CMSSW CMSSW_7_6_3_patch2
cd cattools/src
cmsenv
git cms-merge-topic vallot:cat76x
git clone git@github.com:vallot/CATTools.git
cd CATTools
git submodule init
git submodule update
git checkout -b prod v7-6-5

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20
cd $SRT_CMSSW_BASE_SCRAMRTDEL/src/CATTools/CatProducer/prod

catGetDatasetInfo v7-6-5
submitCrab3.py -n v7-6-5 -s

```
Samples are stored in KISTI, in the usual ?




### 2016 March v7-6-4

Production settings can be found in  [catDefinitions_cfi](https://github.com/vallot/CATTools/blob/v7-6-4/CatProducer/python/catDefinitions_cfi.py)


Full sample information can be found in the google spreadsheet
 * [Google Spreadsheet for v7-6-4](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=600658293)
```bash

scram p -n cattools CMSSW CMSSW_7_6_3_patch2
cd cattools/src
cmsenv
git cms-merge-topic vallot:cat76x
git clone git@github.com:vallot/CATTools.git
cd CATTools
git submodule init
git submodule update
git checkout -b prod v7-6-4

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20
cd $SRT_CMSSW_BASE_SCRAMRTDEL/src/CATTools/CatProducer/prod

catGetDatasetInfo v7-6-4
submitCrab3.py -n v7-6-4 -s

```
Samples are stored in KISTI, in the usual /store/group/CAT/ directory.


### 2016 February v7-6-3

Production settings can be found in  [catDefinitions_cfi](https://github.com/vallot/CATTools/blob/v7-6-3/CatProducer/python/catDefinitions_cfi.py)


Full sample information can be found in the google spreadsheet
 * [Google Spreadsheet for v7-6-3](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=266478682)
```bash

scram p -n cattools CMSSW CMSSW_7_6_3_patch2
cd cattools/src
cmsenv
git cms-merge-topic vallot:cat76x
git clone git@github.com:vallot/CATTools.git
cd CATTools
git submodule init
git submodule update
git checkout -b prod v7-6-3

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20
cd $SRT_CMSSW_BASE_SCRAMRTDEL/src/CATTools/CatProducer/prod

catGetDatasetInfo v7-6-3
submitCrab3.py -n v7-6-3 -s

```
Samples are stored in KISTI, in the usual /store/group/CAT/ directory.

Issues!
no metNoHF, so met cannot be used with silver JSON

fixes
- genWeights are not handled correct way and every weights are moved to "otherweights" collection. to be fixed
- PseudoTopProducer is updated
- electron momentum smearing applied


### 2016 February v7-6-2

Production settings can be found in  [catDefinitions_cfi](https://github.com/vallot/CATTools/blob/v7-6-2/CatProducer/python/catDefinitions_cfi.py)


Full sample information can be found in the google spreadsheet
 * [Google Spreadsheet for v7-6-2](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=1966334211)
```bash

scram p -n cattools CMSSW CMSSW_7_6_3_patch2
cd cattools/src
cmsenv
git cms-merge-topic vallot:cat76x
git clone git@github.com:vallot/CATTools.git
cd CATTools
git submodule init
git submodule update
git checkout -b prod v7-6-2

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20
cd $SRT_CMSSW_BASE_SCRAMRTDEL/src/CATTools/CatProducer/prod

catGetDatasetInfo v7-6-2
submitCrab3.py -n v7-6-2 -s

```
Samples are stored in KISTI, in the usual /store/group/CAT/ directory.

Issues!
no metNoHF, so met cannot be used with silver JSON

fixes
- genWeights are not handled correct way and every weights are moved to "otherweights" collection. to be fixed
- PseudoTopProducer is updated
- electron momentum smearing applied

### 2016 January v7-6-1

Production settings can be found in  [catDefinitions_cfi](https://github.com/vallot/CATTools/blob/v7-6-1/CatProducer/python/catDefinitions_cfi.py)


Full sample information can be found in the google spreadsheet
 * [Google Spreadsheet for v7-6-1](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=1617837617)
```bash

scram p -n cattools CMSSW CMSSW_7_6_3_patch2
cd cattools/src
cmsenv
git cms-merge-topic vallot:cat76x
git clone git@github.com:vallot/CATTools.git
cd CATTools
git submodule init
git submodule update
git checkout -b prod v7-6-1

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20
cd $SRT_CMSSW_BASE_SCRAMRTDEL/src/CATTools/CatProducer/prod

catGetDatasetInfo v7-6-1
submitCrab3.py -n v7-6-1 -s

```
Samples are stored in KISTI, in the usual /store/group/CAT/ directory.


### 2015 November v7-4-6
2015 September v7-4-6 RunIISpring15DR74-Asympt25ns Production settings.

 * JEC Summer15_25nsV6
 * Cert_246908-260627_13TeV_PromptReco_Collisions15_25ns_JSON.txt
 * Cert_246908-260627_13TeV_PromptReco_Collisions15_25ns_JSON_Silver.txt

Full sample information can be found in the google spreadsheet
 * [Google Spreadsheet for v7-4-6](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=1087889200)
```bash
scram p -n cattools CMSSW CMSSW_7_4_15
cd cattools/src
cmsenv
git cms-merge-topic vallot:cat75x
git cms-addpkg RecoMET/METPUSubtraction
git clone https://github.com/rfriese/RecoMET-METPUSubtraction RecoMET/METPUSubtraction/data -b 74X-13TeV-50nsData-September2015
rm -rf RecoMET/METPUSubtraction/data/.git

git clone git@github.com:vallot/CATTools.git
cd CATTools
git submodule init
git submodule update
git checkout -b prod v7-4-6

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20
cd $SRT_CMSSW_BASE_SCRAMRTDEL/src/CATTools/CatProducer/prod

catGetDatasetInfo v7-4-6
submitCrab3.py -n v7-4-6 -b 1 -s
submitCrab3.py -n v7-4-6 -b 2 -s

```
Samples are stored in KISTI, in the usual /store/group/CAT/ directory.


### 2015 November v7-4-5
2015 September v7-4-5 RunIISpring15DR74-Asympt25ns Production settings.

JEC Summer15_25nsV6

Full sample information can be found in the google spreadsheet
 * [Google Spreadsheet for v7-4-5](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=519625370)
```bash
scram p -n cattools CMSSW CMSSW_7_4_15
cd cattools/src
cmsenv
git cms-merge-topic vallot:cat75x
git cms-addpkg RecoMET/METPUSubtraction
git clone https://github.com/rfriese/RecoMET-METPUSubtraction RecoMET/METPUSubtraction/data -b 74X-13TeV-50nsData-September2015
rm -rf RecoMET/METPUSubtraction/data/.git

git clone git@github.com:vallot/CATTools.git
cd CATTools
git submodule init
git submodule update
git checkout -b prod v7-4-5

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20
cd $SRT_CMSSW_BASE_SCRAMRTDEL/src/CATTools/CatProducer/prod

submitCrab3.py -n v7-4-5 -b 1 -s
submitCrab3.py -n v7-4-5 -b 2 -s

```
Samples are stored in KISTI, in the usual /store/group/CAT/ directory.

### 2015 October v7-4-4
2015 September v7-4-4 RunIISpring15DR74-Asympt25ns Production settings.
Full sample information can be found in the google spreadsheet
 * [Google Spreadsheet for v7-4-4](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=1038794205)
```bash
scram p -n cattools CMSSW CMSSW_7_4_15
cd cattools/src
cmsenv
git cms-merge-topic vallot:cat75x
git cms-addpkg RecoMET/METPUSubtraction
git clone https://github.com/rfriese/RecoMET-METPUSubtraction RecoMET/METPUSubtraction/data -b 74X-13TeV-50nsData-September2015
rm -rf RecoMET/METPUSubtraction/data/.git

git clone git@github.com:vallot/CATTools.git
cd CATTools
git submodule init
git submodule update
git checkout -b prod v7-4-4

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20
cd $SRT_CMSSW_BASE_SCRAMRTDEL/src/CATTools/CatProducer/prod

./submitCrab3.py -n v7-4-4 -i MC/prod_MCRUN2_74_V9-25ns-RunIISpring15MiniAODv2.txt -g 74X_mcRun2_asymptotic_v2 -s
./submitCrab3.py -n v7-4-4 -i MC/prod_MCRUN2_74_V9-25ns-RunIISpring15MiniAODv2-qcd.txt -g 74X_mcRun2_asymptotic_v2 -s
./submitCrab3.py -n v7-4-4 -i RD/prod_Run2015-25ns-RunIISpring15MiniAODv2.txt  -g 74X_dataRun2_reMiniAOD_v0 -l LumiMask/Cert_246908-258750_13TeV_PromptReco_Collisions15_25ns_JSON.txt -s
```

Samples are stored in KISTI, in the usual /store/group/CAT/ directory.

### 2015 October v7-4-3
2015 September v7-4-3 RunIISpring15DR74-Asympt25ns Production settings.
Full sample information can be found in the google spreadsheet
 * [Google Spreadsheet for v7-4-3](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=512197961)
```bash
scram p -n cattools CMSSW CMSSW_7_4_14
cd cattools/src
cmsenv

git-cms-init
git cms-merge-topic vallot:cat75x # includes jhgoh:PseudoTop and 11559
git cms-addpkg RecoEgamma/ElectronIdentification
git cms-addpkg RecoMET/METPUSubtraction
git clone https://github.com/cms-jet/JetToolbox.git JMEAnalysis/JetToolbox -b jetToolbox_74X
git clone https://github.com/rfriese/RecoMET-METPUSubtraction RecoMET/METPUSubtraction/data -b 74X-13TeV-50nsData-September2015
rm -rf RecoMET/METPUSubtraction/data/.git

git clone https://github.com/vallot/CATTools.git -n
cd CATTools
git submodule init
git submodule update
git checkout -b prod v7-4-3

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20
cd $SRT_CMSSW_BASE_SCRAMRTDEL/src/CATTools/CatProducer/prod

./submitCrab3.py -n v7-4-3 -i MC/prod_RunIISpring15DR74-Asympt25ns_MCRUN2_74_V9.txt -g 74X_mcRun2_asymptotic_v2 -s
./submitCrab3.py -n v7-4-3 -i RD/prod_Run2015-25ns-v1.txt  -g 74X_dataRun2_Prompt_v4 -s
```

Samples are stored in KISTI, in the usual /store/group/CAT/ directory.
List of data sets produced can be found in 
 * [prod_RunIISpring15DR74-Asympt25ns_MCRUN2_74_V9.txt](https://github.com/vallot/CATTools/blob/v7-4-3/CatProducer/prod/MC/prod_RunIISpring15DR74-Asympt25ns_MCRUN2_74_V9.txt)
 * [prod_Run2015-25ns-v1.txt](https://github.com/vallot/CATTools/blob/v7-4-3/CatProducer/prod/RD/prod_Run2015-25ns-v1.txt)


### 2015 September v7-4-2
2015 September v7-4-2 RunIISpring15DR74-Asympt25ns Production settings.
Full sample information can be found in the google spreadsheet
 * [Google Spreadsheet for v7-4-2](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=398123591)
```bash
scram p -n cattools CMSSW CMSSW_7_4_12_patch4
cd cattools/src
cmsenv
git-cms-init
git cms-merge-topic ikrav:egm_id_7.4.12_v1
git cms-merge-topic jhgoh:PseudoTop
git-cms-merge-topic 11559
# git cms-merge-topic YoungKwonJo:NewGenHFHadronMatcher_cmssw747p2
git clone https://github.com/cms-jet/JetToolbox.git JMEAnalysis/JetToolbox -b jetToolbox_74X

git cms-addpkg RecoMET/METPUSubtraction
git clone https://github.com/rfriese/RecoMET-METPUSubtraction RecoMET/METPUSubtraction/data -b 74X-13TeV-Summer15-July2015
rm -rf RecoMET/METPUSubtraction/data/.git
git cms-merge-topic jshlee:from-CMSSW_7_4_12_patch4

git clone https://github.com/vallot/CATTools.git -n
cd CATTools
git submodule init
git submodule update
git checkout -b prod v7-4-2

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20
cd $SRT_CMSSW_BASE_SCRAMRTDEL/src/CATTools/CatProducer/prod

./submitCrab3.py -n v7-4-2 -i MC/prod_RunIISpring15DR74-Asympt25ns_MCRUN2_74_V9.txt -g 74X_mcRun2_asymptotic_v2 -s
./submitCrab3.py -n v7-4-2 -i RD/prod_Run2015-25ns-v1.txt  -g 74X_dataRun2_v2 -s
```

Samples are stored in KISTI, in the usual /store/group/CAT/ directory.
List of data sets produced can be found in 
 * [prod_RunIISpring15DR74-Asympt25ns_MCRUN2_74_V9.txt](https://github.com/vallot/CATTools/blob/v7-4-2/CatProducer/prod/MC/prod_RunIISpring15DR74-Asympt25ns_MCRUN2_74_V9.txt)
 * [prod_Run2015-25ns-v1.txt](https://github.com/vallot/CATTools/blob/v7-4-2/CatProducer/prod/RD/prod_Run2015-25ns-v1.txt)

### 2015 September v7-4-1 RunIISpring15DR74-Asympt25ns Production
Production settings.
 * [Google Spreadsheet for v7-4-1](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=212761185)

```bash
scram p -n cat74 CMSSW CMSSW_7_4_7_patch2
cd cat74/src
cmsenv
git cms-addpkg TopQuarkAnalysis/TopEventProducers
git cms-addpkg CommonTools/PileupAlgos
git cms-addpkg RecoMET/METPUSubtraction
git cms-merge-topic jhgoh:PseudoTop
git cms-merge-topic nhanvtran:puppi-etadep-746p2-v8
git cms-merge-topic cms-met:METCorUnc74X
git clone https://github.com/cms-jet/JetToolbox.git JMEAnalysis/JetToolbox -b jetToolbox_74X
git clone https://github.com/rfriese/RecoMET-METPUSubtraction RecoMET/METPUSubtraction/data -b 74X-13TeV-Summer15-July2015
rm -rf RecoMET/METPUSubtraction/data/.git
git cms-merge-topic ikrav:egm_id_747_v2
git cms-merge-topic YoungKwonJo:NewGenHFHadronMatcher_cmssw747p2

git clone https://github.com/vallot/CATTools.git -n
cd CATTools
git submodule init
git submodule update
git checkout -b v741 v7-4-1

cd $CMSSW_BASE/src
scram setup lhapdf
scram b -j 20
cd $SRT_CMSSW_BASE_SCRAMRTDEL/src/CATTools/CatProducer/prod

./submitCrab3.py -n v7-4-1 -i MC/prod_RunIISpring15DR74-Asympt25ns_MCRUN2_74_V9.txt -g 74X_mcRun2_asymptotic_v2 -s
./submitCrab3.py -n v7-4-1 -i RD/prod_Run2015C-PromptReco-v1.txt  -g 74X_dataRun2_v2 -s
```

Samples are stored in KISTI, in the usual /store/group/CAT/ directory.
List of data sets produced can be found in 
 * [prod_RunIISpring15DR74-Asympt25ns_MCRUN2_74_V9.txt](https://github.com/vallot/CATTools/blob/v7-4-1/CatProducer/prod/MC/prod_RunIISpring15DR74-Asympt25ns_MCRUN2_74_V9.txt)
 * [prod_Run2015C-PromptReco-v1.txt](https://github.com/vallot/CATTools/blob/v7-4-1/CatProducer/prod/RD/prod_Run2015C-PromptReco-v1.txt)