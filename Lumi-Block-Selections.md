In your analysis/ntupler cfg file, insert

    from FWCore.PythonUtilities.LumiList import LumiList
    lumiList = LumiList('Cert_246908-259891_13TeV_PromptReco_Collisions15_25ns_JSON.txt')
    process.source.lumisToProcess = lumiList.getVLuminosityBlockRange()
