### V9_X_Bleeding_Edge

```
cmsrel CMSSW_9_4_5_cand1
cd CMSSW_9_4_5_cand1/src
cmsenv
git cms-addpkg PhysicsTools/PatAlgos
git clone https://github.com/vallot/CATTools -b cat90x 
scram b -j 8
```
For production
```
cd CATTools/CatProducer/prod
cmsRun PAT2CAT_cfg.py
./submitCrab3.py -n cat90x_BleedingEdge -i sample.txt -s
```
Features
* add mva electron ID for 2017