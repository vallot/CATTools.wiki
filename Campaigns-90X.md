90X Recipe is under construction, this is for initial testings.

samples to process:
https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit#gid=237113694

Initial setup
```
source /cvmfs/cms.cern.ch/crab3/crab.sh
cmsrel CMSSW_9_2_14_patch2
cd CMSSW_9_2_14_patch2/src
cmsenv
git-cms-init
git clone https://github.com/vallot/CATTools -b cat90x
scram b -j8
```

Retrieve latest dataset list
```
catGetDatasetInfo v9-0-0
```
Then the dataset information is kept in `CATTools/CatAnalyzer/data/dataset/dataset.json`. This json file contains details of dataset information and the production will be based on this information.

```
[
    {
        "DataSetName": "/SingleMuon/Run2016B-03Feb2017_ver2-v2/MINIAOD",
        "avgWgt": 1.0,
        "colour": 0,
        "lumi": 0.0,
        "name": "SingleMuon_Run2016B",
        "nevt": 158145722,
        "options": "globalTag=80X_dataRun2_2016SeptRepro_v7,doSkim=1",
        "path": "/store/group/CAT/v8-0-8/SingleMuon/Run2016B-03Feb2017_ver2-v2/171126_141240",
        "title": "SingleMuon",
        "type": "Data",
        "xsec": 0.0
    },
    {
        "DataSetName": "/SingleMuon/Run2016C-03Feb2017-v1/MINIAOD",
        "avgWgt": 1.0,
        "colour": 0,
        "lumi": 0.0,
        "name": "SingleMuon_Run2016C",
        "nevt": 67441308,
        "options": "globalTag=80X_dataRun2_2016SeptRepro_v7,doSkim=1",
        "path": "/store/group/CAT/v8-0-8/SingleMuon/Run2016C-03Feb2017-v1/171126_141429",
        "title": "SingleMuon",
        "type": "Data",
        "xsec": 0.0
    }
}
```

Edit this file (or copy) if you want change options or remove un-necessary datasets, add new ones, etc.

Before submitting jobs, verify your setup is correct.

```
cd CATTools/CatProducer/test
scram b runtests
```

This should not raise any error.

To produce single catTuple, you can test like this:
```
cd $CMSSW_BASE/src/CATTools/CatProducer/prod
cmsRun PAT2CAT_cfg.py \
  'maxEvents=100' 'runOnMC=0' 'useMiniAOD=1' 'globalTag=92X_dataRun2_Prompt_v11'
```

Then you are ready to submit jobs. Before submitting your job, you have to remove some heavily large files.
```
## Production only - remove large files because of limitation in crab job file size
rm -f CATTools/CatAnalyzer/data/KinReco_input.root
rm -f CATTools/CatAnalyzer/data/KoreaDesyKinRecoInput.root
rm -f CATTools/CatAnalyzer/data/KoreaKinRecoInput_pseudo.root
rm -f CATTools/CatAnalyzer/data/desyKinRecoInput.root
#rm -rf RecoEgamma/ElectronIdentification/data/Spring15
#rm -rf RecoEgamma/PhotonIdentification/data/Spring15 RecoEgamma/PhotonIdentification/data/PHYS14
```


```
cd $CMSSW_BASE/src/CATTools/CatProducer/prod
./submitCrabFromJSON.py $CMSSW_BASE/src/CATTools/CatAnalyzer/data/dataset/dataset.json v900
```

then the prod will start soon.