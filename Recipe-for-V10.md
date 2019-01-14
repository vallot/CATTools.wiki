### V10_X_Bleeding_Edge

```
cmsrel CMSSW_10_4_0_patch1
cd CMSSW_10_4_0_patch1/src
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

## Production only - remove large files because of limitation in crab job file size
rm -f CATTools/CatAnalyzer/data/KinReco_input.root
rm -f CATTools/CatAnalyzer/data/KoreaDesyKinRecoInput.root
rm -f CATTools/CatAnalyzer/data/KoreaKinRecoInput_pseudo.root
rm -f CATTools/CatAnalyzer/data/desyKinRecoInput.root
```
**For production**
```
./submitCrab3.py -n V10_0 -i mcsamples.txt -s
./submitCrab3.py -n V10_0 -i datasamples.txt -s
```
