Welcome to the MCProduction wiki

0. Login to LPC el8 cluster.
1. To use the slc7 environment use ```cmssw-el7 --bind /uscms_data/d1/[Your username] --bind /uscms_data/d2/```
2. Setup the CMSSW enviorment using
```
cmsrel CMSSW_10_6_20
cd CMSSW_10_6_20/src
cmsenv
git clone https://github.com/rchudasa/MCProduction.git
scram b -j8
```
3. Prepare scripts and submit jobs:
Step 1: Command used to generate Gen-sim script: 
```
cmsDriver.py Configuration/GenProduction/python/JME-RunIIFall18GS-00009-fragment.py --python_filename check_threading_QCD_Pt-15to7000_TuneCP5_13TeV_pythia8_GEN-SIM_cfg.py --eventcontent RAWSIM --customise Configuration/DataProcessing/Utils.addMonitoring --datatier GEN-SIM --fileout file:QCD_Pt-15to7000_TuneCP5_13TeV_pythia8_GEN-SIM.root --conditions 106X_upgrade2018_realistic_v4 --beamspot Realistic25ns13TeVEarly2018Collision --step GEN,SIM --geometry DB:Extended --era Run2_2018 --no_exec --mc -n 100 --nThreads 4
```
Submit the jobs using crabConfig script

4. Submit the Digi-reco jobs

Step 2: Command used to generate Digi-reco script: 
```
--python_filename digiToRecoStep_cfg.py --eventcontent AODSIM --customise Configuration/DataProcessing/Utils.addMonitoring --datatier GEN-SIM-DIGI-RAW-RECO --fileout file:digiToRecoStep.root --pileup_input dbs:/Neutrino_E-10_gun/RunIISummer20ULPrePremix-UL18_106X_upgrade2018_realistic_v11_L1v1-v2/PREMIX --conditions 106X_upgrade2018_realistic_v11_L1v1 --step DIGI,DATAMIX,L1,DIGI2RAW,HLT:@fake,RAW2DIGI,L1Reco,RECO --procModifiers premix_stage2 --geometry DB:Extended --filein file:QCD_Pt-15to7000_TuneCP5_13TeV_pythia8_GEN-SIM.root --datamix PreMix --era Run2_2018 --runUnscheduled --customise_commands 'process.AODSIMoutput.outputCommands.extend(['keep *_simSiPixelDigis_*_*','keep *_simSiStripDigis_*_*','keep *_siPixelClusters_*_*',	'keep *_siStripClusters_*_*','keep *_g4SimHits_*_*','keep *_generalTracks_*_*','keep *_siStripMatchedRecHits_*_*','keep *_siPixelRecHits_*_*','keep *_ecalPreshowerRecHit_*_*','keep *_ecalRecHit_*_*','keep *_hbhereco_*_*','keep *_hbheprereco_*_*','keep *_hfprereco_*_*','keep *_hfreco_*_*','keep *_horeco_*_*'])' --no_exec --mc -n 100
```
The above digi-reco script does not include 2018 HLT menu, therefore to add the trigger menu properly, use the following steps instead of step 2. 

Updated step2: 
```
cmsDriver.py  --python_filename HToAA4Tau_DIGIPremix_cfg.py --eventcontent PREMIXRAW --customise Configuration/DataProcessing/Utils.addMonitoring --datatier GEN-SIM-DIGI --fileout file:HToAA4Tau_DIGIPremix.root --pileup_input "dbs:/Neutrino_E-10_gun/RunIISummer20ULPrePremix-UL18_106X_upgrade2018_realistic_v11_L1v1-v2/PREMIX" --conditions 106X_upgrade2018_realistic_v11_L1v1 --step DIGI,DATAMIX,L1,DIGI2RAW --procModifiers premix_stage2 --geometry DB:Extended --filein file:TOP-RunIISummer20UL18SIM-00003.root --datamix PreMix --era Run2_2018 --runUnscheduled --no_exec --mc -n $100
```
Step 3: Setup the CMSSW to include HLT


