# CATTuple production
Please, fellow below instruction.

## 1. Prepare for Job submit

1. Create new tab to prodcution at [google doc](https://docs.google.com/spreadsheets/d/1rWM3AlFKO8IJVaeoQkWZYWwSvicQ1QCXYSzH74QyZqE/edit)
에 dummy 샘플 리스트 생성
  * Recommend) Clone from last version's page.
  * Please, set the cell color to red to prevent to use bad dataset.
2. Modify catGetDatasetInfo to add new page's gid
    * On google spreadsheet, you can find gid from address bar. egs) gid=12345678
    * Add this gid to catGetDatasetInfo scripts's dict list. [catGetDatasetInfo#L16](https://github.com/vallot/CATTools/blob/cat76x/CatAnalyzer/scripts/catGetDatasetInfo#L16)
3. **Run catGetDatasetInfo** script to download "dataset json" from Google SpreadSheet.

## 2. crab job submit
1. Submit crab jobs by using "submitCrab3.py" script on prod directory.
2. Manage the crab jobs : "crab status" and resubmit failed jobs.
  * It will take 2 day ~ 1 week to finished.( Dependant to site tranfser Quality)
  * Notice) Real data must be 100% success.
  * Info) For MC dataset, few failed tasks are tolerated to analysis.
3. For real data, please make a "processedLumis json" file by using "crab report"
4. "processedLumis json" will be made for silver JSON. So, we need to make golden JSON version.[joinLumiJsonByAnd](https://github.com/cms-kr/hep-tools/blob/master/joinLumiJsonByAnd) is useful to generate golden json ```joinLumiJsonByAnd $CMSSW_BASE/src/CATTools/CatProducer/data/LumiMask/
Cert_13TeV_16Dec2015ReReco_Collisions15_25ns_JSON.txt```
5. Copy theses "processedlumi json" and additional information files to /xrootd/store/group/CAT dir

## 3. Validation and update Google spreadsheet
1. Update LFN path to google doc. ( start with "/store/group/CAT". Please, see last version page. )
   1. These LFN paths are found from "catGetDatasetInfo" script's result.
2. Run catGetDatasetInfo again to check the updated paths and create filelists.
3. Calculate total visited events. 
  * `for i in dataset_*.txt; do cat $i | grep -v '^#' | xargs -P20 -n1 edmFileUtil | grep events | awk '{x+=$6}END{print "'$i' " x}'; done`
  * It takes very long time to scan files.
  * If you find broken files, you need to modify dataset_*.txt file to remove(comment) trouble files.
  * Update dataset's total event number and cells color also roll back.  
4. Calculate dataset's luminosity
  * `brilcalc lumi --normtag /afs/cern.ch/user/l/lumipro/public/normtag_file/OfflineNormtagV2.json -i processedLumis.json -b stable -u /pb`
  * Please, use latest normtag from PdmV homepage or lumi group's hypernews. (Wrong normtag can change luminosity.)
  * 간이로는 input json파일을 넣어서 계산할 수 있으나 실제 process 된 데이터의 정확한 lumi를 데이터셋 별로 계산하려면 processedlumis파일이 필요함
  * Input lumi value to real data's lumi column cell.

## (Draft) TTLL Validation
TTLL analyzer를 모든 샘플에 대해 실행해 validation합니다. 

```bash
cd $CMSSW_BASE/src/CATTools/CatAnalysis/test/TTLL
./pass1.1_eventSel.py
cd pass1
./submit_sig_central.sh; ./submit_bkg_central.sh; ./submit_dat_central.sh
```

condor잡이 다 끝나면 다음을 실행합니다. 
```cd ..
pass1.2_cleanup.py
pass2.1_selectSamples.py
pass2.2_scaleMerge.py
pass2.3_DYEstimation.py
pass2.4_preview.py
```

## (Draft) 데이터 샘플 리스트 finalize
production이 완료되어 gDoc 입력까지 완료되었으면 이를 [git](https://github.com/vallot/CATTools-dataset)에 올립니다.

  * 기존 production에서 일부를 수정하는 경우
```
$CMSSW_BASE/src/CATTools/CatAnalyzer/data/dataset
git checkout v76X
git pull
catGetDatasetInfo
## gDoc에서 production note를 보고 제거할 파일이 있으면 파일 리스트를 직접 열어 주석처리한다. 
git commit -m 'updated sample information' -a
git push
git tag v763_p1
git push --tags
```

  * 새로운 production sample을 추가하는 경우
```
$CMSSW_BASE/src/CATTools/CatAnalyzer/data/dataset
## Move previous contents in head branch to legacy, previous prod can be modified in some cases
git reset --hard
git fetch
git checkout v76X-legacy
git merge v76X
git commit -m 'merged latest prod' -a
git push origin v76X-legacy

## Update the master
git checkout v76X
catGetDatasetInfo
## gDoc에서 production note를 보고 제거할 파일이 있으면 파일 리스트를 직접 열어 주석처리한다.
git commit -m 'new production' -a
git push
git tag v764
git push --tags
```

