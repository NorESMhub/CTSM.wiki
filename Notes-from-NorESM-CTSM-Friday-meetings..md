NorESM3.0-FATES project board. 
https://github.com/orgs/NorESMhub/projects/5

Plans for simulations
https://github.com/orgs/NorESMhub/projects/9

## Dec 18th 2026

- WINS 
   - Only wins!
   - Runs continue to not crash.
   - It's Christmas!
   - Lots of niggly things fixed in CMIP7prep. (thanks Marit and Jessie!)
   - Karstein had a NorESM intro. 
   - Bergen people have a grant to do DA calibration. 
   - Zosia's spinup working

- To discuss 
   - Description paper
   - Calibration workflow 
   - OKing the runs for CMORization. 
       
      



## Dec 11th 2026

- WINS
   - Ongoing not crashed NorESM simulations. 
   - FATES comparisons with hi-res biomass density and height distribution plots are a) possible and b) not too bad. 
   - New global total widget on CMIP7 tracker :) 

- Not wins
   - CMORization is very hard.
   - Discovered that there is a tendency for pasture to be dead in animated simulations. 

- To discuss
   - Various CMIP7prep issues.



   - Contingencies for holidays. 
      - If the LU forcing for four missing scenarios happens, Matvey will leave instructions for how to add them.
      - Expt. with 2021 steady state initial conditions. We don't know which one it is. Dirk or Steve do know. 

- To Do 
   - Land-hist. Clarify when to spin up, but probably 1850. https://wcrp-cmip.github.io/cmip7-guidance/latest/CMIP7/Experiment_set_up_and_Forcings/land-hist/
   - Will help with testing CMIP machinery. 

- WINS
   - Zosia has set up FATES for fire PPE work :)
   - Jessie is done with WIEMIP! 
   - Coupled simulations still going 
   - Mortality fixes in new AI4PEX simulations. 
   
- NOT WINS
   - CMORization needs more attention
   - Rather urgent deliverable NextGenCarbon tuning infrastructure. 


- To discuss
   - Mortality fixes in Scenarios. 
      - Logging and impact mortality fixes on Jessie' branch. 
      - Test PRs already on FATES/noresm

   - Extensions. No LU extensions for the scenarios in question. Will be created in due course... (downstream of LUH3) 
   - Reconciling FATES release. 
      - Adrianna running NOCOMP spinups for CLM release. 
      - Matter of (Matvey's) time in fixing up the land only configurations. No I2000 cases in NorESM, for example 
      - All defaults are on the NGEET repo for e.g. norman. 
      - Make issue that changes the defaults for norman/twostream. 

   - CMIP7 prep discussion
      - Marit has a PR on soil pools. 
      - 

   - Retuning for MM simulations. Kjetil needs to start MM spinup early next week. 
   - Single site tuning strategy for biomass biases. 

- TO DO
   - Test / pull in the mortality flux PRs: Matvey
   - Make PR for fix to https://github.com/NGEET/fates/issues/1644 JESSIE 
   - Add the fields we know we do not want to https://github.com/ESMCI/cmip7-prep/pull/192.  Looking at the https://ns9560k.web.sigma2.no/datalake/diagnostics/noresm/cmip7_planning/validation/n1850esmGHGGaxg.LM.nor30b27.003.20261024/index.html 
for the missing fields. 



<img width="893" height="155" alt="image" src="https://github.com/user-attachments/assets/0eb7cd1e-1c20-4aa3-bbf8-38c219908494" />

<img width="1327" height="1345" alt="image" src="https://github.com/user-attachments/assets/733d9047-b297-4717-872d-4c15084ff992" />


- Out of date defaults for I2000Clm60FatesCrujraRs compset in Zosia's runs


## Nov 27th 2026
- WINS
   - CMIP7 simulations still going :)
   - C4MIP simulations mostly done and Flat10MIP ongoing
   - Inputs aren't going to be deleted for some more time... 
   - Jessie is done with WIEMIP! :) 

- NOT WINS
   - Discovered bugs in mortality units that make some of the outputs inviable.
   - 

- To Discuss
   - What do do with unit change issues.  Try and fix asap to add in before the scenarios start. 
   - Population density from last week. This is done :) 
   - High dimensional output in CMIP7-prep
   - Land MIP instructions somewhat missing. 
   - High output last 20 years simulation. 

- To Do  
   - Merge extensions PR: Jessie. 
   - Scenario compsets and land use 
   - Make PRs for the mortality units issues to noresm3_0_rel branch : Rosie 
https://github.com/NGEET/fates/issues/1644
https://github.com/NGEET/fates/issues/1651
https://github.com/NGEET/fates/issues/1650
   - Bonus add fields for outputting the missing components of mortality_cflux_pf

   - 

Matvey leaving on 14th Dec. 


## Nov 20th 2026
- WINS
   - Historical simulations still going
   - CLM tutorial seemed to go OK and people had lots of questions about exotic uses for FATES

- NOT WINS
   - Unsure what to do wrt the year boundary issue. Probably we do not need to prioritise this right now.

- To Discuss
   - CMIP7 usermods changes PR
       - Some variables in 3h tape are not actually needed. 
       - Instantaneous VEGC_LU is needed. 
       - Can't do any of the other _LU instantaneous outputs but those are requested by LUMIP and LUMIP is not actually a thing any more. 


   - Population density data for scenarios (Fang Li, not on Derecho.)
   - LU scenario forcing files
      - LN HL HL-ext
      - f19 y2000 land-use forcing files? (for Zosia)
   - Testing CMORization of higher dim. variables. 

- To Do
   - Wait on and/or pester NCAR to process the population density. 
   - Kjetil will reply to Mariana. 
   - Matvey to make changes to usermods PR
   - Matvey to make a script to change permissions for Kjetil & Jessie's data storage. Relating to https://github.com/NorESMhub/cime/pull/122
  
- Simulations
   - DA-MIP first, and then scenarios. Øyvind doing those. 
   - ScenarioMIP waiting on forcings. 



## Nov 13th 2026
- WINS
   - Fix for small patches seems ready to go.  Plan is to add Marit's fix to the release branch of NorESM3 and then maybe use Ryan's fix for development/NGEET? 
   - Finished ESM-hist! 
   - CMIP7 simulation tracker dashboard :) 
   - Global Carbon Budget plots look pretty good wrt FATES results. 
   - Marit is going to Greece.

- NOT WINS
   - Still have year boundary issue
   - Microsoft is all messed up. Need to have a google chat instead? 
   - Mid-20thC forest clearing flux causes 20ppm high deviation in emissions-driven historical runs 
   - Marit away next week. 

- To Discuss
   - CMORization/CMIP prep testing 
      - Workflow stopped when it encountered a missing variable.  Needs to be set to keep going. Change so that this is the default. 
      - New code which deals with the additional dimension outputs to be tested.
      -  
   - Year boundary issue: can't reproduce in offline forcing... Is definitely land as Mats test isolated the impact of the land. 
   - Small patch fix. When to bring in? 
      - 1a. At the end of all the 2deg historical runs? 
      - 1b. After three first historical runs but before the last 2 historical runs? 
      - 2. After the 2deg Scenario runs but before the 1deg historical runs? 
      - 3. As soon as possible irrespective and document what we did with the namelist? 

- To Do
   - Offline future? scenarios with and without the bug fix at ne16?
   - Land use driver generation : needed for Scenario compsets. Need to tell Dirk where the existing compsets are via his issue.  
      - Jessie has created the scenario forcing for VL and H and maybe M. 
      - HL & LN need creating. 
      - ML L are still missing from CMIP/Louise. 
      - Extensions for most of these are missing. 
      - Need to make a note of which forcings need regenerating on the FATES tool repo. Matvey can note which ones need to be remade. 
   - Edit Jorg's issues to tell him to change the namelist option for runs 4 & 5 if available. 
   - Make history file differences for the restarted and not restarted year boundary runs to try and focus on where they differences might be. 

- Misc 
   - Bill Collins visit. 
   - CLM tutorial. 


## Dec 6th 2026

- WINS
   - FATES has probably the only remotely defensible simulation of the ecology of the Amazon in CMIP7 
   - CMORization tool is amazing. :) 
   - Jessie successfully killed trees in AI4PEX simulations. 

- NOT WINS
   - Ongoing bugfix complexity
   - PE layout concerns (non-BFB changes) 

- To Discuss
   - Ongoing bugfix complexity
      - Ryans fix creates large differences in VegC (1Gt/20 years). And possibly has infinite loops. Fixing these still generates large differences. 
      - Marit's fix does not change answers noticeably. 
      - Tests do fix the bug :) 
      - We still need to review Marit's fix as it is mostly vibe-coded :) 
      

   - PE layout concerns (non-BFB changes) 
      - Year boundary problem. Is it caused by land use? Can we run with PotVeg?  Not spun up... Jessie has a spun up potential vegetation? 
      - Need to figure out the minimum test that captures the error (Dec28-1Jan) (Mariana)
      - Maybe do a report on the code to scan for elements that are triggered by the end of the year. 

   - Various CMORization niggles. (https://github.com/ESMCI/cmip7-prep/issues/) 

- To Do 
   - Review Marit's code. 
   - Matvey to sanitise Marit's PR. 
   - Ideally add some more comments to functions of PR. 
   - Mariana to follow up Matveys 5y ERP tests 

## Oct 29th 2026
- WINS
   - Sigma2 issues seems slightly less bad.
   - CMOR diagnostics dashboard thing is awesome. 
   - CMIP7 hyper-author paper/model-developer-advocacy project gaining momentum. 
   - Jan Ivar is keen to get involved in land things, esp Norway simulations and calibration/DA workflows. 
   - 

- Not Wins
   - WIEMIP data is very distracting and interesting. 
 
- To discuss
   - Historical simulations - what to do about tiny patch/LU fix? Continue historical, check climate. Fix comes in with beta29. Included in scenarios.
   - Cmor issues
   - Hui's crop modeling project. 
   - AI4PEX tree killing issues - try using harvest code - land use file with 100% harvest for first year, 0% other years, logging event code set to Jan 1st - 19500101. 
   - Documentation paper. 
   



## Oct 22nd 2026
- WINS
   - Actually started PI control!
   - Possibly/maybe/temporarily fixed endlessly annoying Sigma2 file deletion issues..
   - Invented a new type of drink. 
   - Greg is merging land use tool updates in to NGEET 

- NOT WINS
   - Endlessly annoying Sigma2 file deletion issues

- To discuss
   - NorESM documentation paper. 
   - FATES documentation paper. 
      - Which simulations to analyse.
      - How to present diagnostics. 

   - CMORization
   - Tiny things fix from Ryan?

   - CLM tutorial/seminar. 
   - Christoph Rüdiger coming on Monday 

## Oct 16th 2026

- WINS
   - Starting PI control?
   - Jessie realizes that there are in fact tiny transitions in the land use files and has redone them all

- NOT WINS
   - Twostream bug. https://github.com/NorESMhub/CTSM/issues/262
   - Matvey is sick :( 

- Issues 
   - Twostream bug 
   - Documentation in NorESM main paper
   - Documentation in FATES paper
   - Documentation in FATES read-the.docs. 
   - NorESM-FATES PR comments. 
   - Need to clean up bias issues. 

- To Do
- Rosie to email Will to ask about what to say for headline CLM updates.
- Rosie: write documentation
- Rosie: make overshoot gifs. 
- To Do: sanity checking of CMORized output plots. 


## Oct 9th 2026
- WINS
   - FATES simulations look pretty good over the Amazon in TRENDY  [Slides here](https://docs.google.com/presentation/d/1skcovn97FJuTxLUAawULsJ4lyXg8AyCDhsx0jGrTo-E/edit?usp=sharing)
   - Matvey did huge PR to NGEET [here](https://github.com/NGEET/fates/pull/1621)
   - Various EU proposals submitted. 

- NOT WINS
   - FATES is a pretty big outlier (with EDv3) in WIEMIP. But maybe this is OK (see above)? 
   - Continuing machine issues with coupled runs, spinup, and Adele's simulations.
   - Need to do a new spinup. Default being that we don't do anything to fix the very high litter pools, but is that something we feel is important?


- Issues
   - Question from Greg: _"Will the NorESM team be pointing to the NGEET/fates maintenance branch/tag that we'll be creating for CTSM after integrating the fixes from [https://github.com/NGEET/fates/pull/1621]   I'm assuming the answer is "no" given what you mentioned Matvey the restart updates that exist in NGEET/fates and not NorESM fates."_



## Sep 25th 2026
- WINS
    - ILAMB TRENDY results look great
    - ILMF was great
    - NextGenCarbon meeting and review good
    - Adele´s simulations are going
     - Marit is at FUTURA 
    - WIEMIP anaysis and papers starting to come together
    - Rosie has a new Mac! 
    - We think wwe can start PI control at 2deg

- NOT WINS
   - Jesssie´s Olivia runs all died. 
   - 1 deg PI control still not there. 

- PRs 
   - FATES tag finished. 
   - CTSM tag still tbd today. 
   - CIME tag will change. We wont be able to run anything with old code. 

- Simulations
   - PI control should be started. Waiting on Beta25 
   - WIEMIP: 
   
- CLM FATES tutorial. NCAR needs a compset. Which works in 1850
   - Needs our updates on NGEET
   - NCAR need to run spinup
   - NCAR needs the land use tool. 
   - There are PRs for the land use tool on FATES repo that Greg/Ryan need to 
   - They will need land use files on regular grids. 

- TO DO 
   - Remind people that the PRs are there and need to be working for the tutorial. 
   - Land only cases for NorESM release. 
   - Forcing files, initial condition files and compsets. 
   - CRUJRA24b goes to present day. 1 degree regular grid.



## Sep 18th 2026


 - WINS:
   - NULL

 - NOT WINS:
   - ne30pg3 ihist is failing with carbon balance in fates

 - PRs:
   - https://github.com/NorESMhub/fates/pull/86
   - https://github.com/NorESMhub/CTSM/pull/256

 - ISSUES:
   - https://github.com/NorESMhub/NorESM3_land_only_dev_simulations/issues/108
   - https://github.com/NorESMhub/CTSM/issues/250

 - TODO:
     - continue ne30 investigating

## Sept 4th 2026

- WINS
   - Kjetil has been pushing a boulder uphill to ge the TRENDY simulations done! 
   - Lots of progress (Jessie, Marit, Matvey, Mariana) on sorting out the CMIP/CMOR pipeline. 
   - The ice sheet looks much better apparently. 
   - CLM-FATES-Nor EMD process complete.
   - Anna WV restarted Monday MetOs meetings. 
   - [ECHOSAT diagnostics](https://github.com/NorESMhub/xesmf_clm_fates_diagnostic/pull/98)  now work and look pretty good. 

- Not Wins
   - General machine slowness issues.  Can't get files out of Olivia for last 5 years of TRENDY. 
   - Ongoing land use bug saga.
   - Large C loss in early 20thC 
   - Potentially large CO2 response in WIEMIP runs (but also large climate response). 

- PRs
   - No PRs! 
   - Beta25. Will add parameter defaults for ice albedo. Plausibly add any logic changes for rangeland?

- Issues
   - Land use drivers problem. H2O, carbon balance and 2stream errors being hit in marginal vegetated areas. Nearly all in Australia. All involve a rangeland transition. 
       - Idea 1. Kill everything including shrubs and grass when we transition to rangeland. 
       - Idea 2. Logging daily not annually. 
       - Kjetil planning to test **CPLHIST x LUC x transientCO2 x 1850climate (TRENDY expt5?) to test coupled model with transient land use issues.  
       - Rosie planning to set off TRENDY 2000-2020 to get at _SZPF outputs. Can test different LUC settings in the meantime. (Use CTSMBeta24 for this...)
       - Parameter file for killing shrubs and grasses is [here](https://github.com/NorESMhub/fates/pull/86)

   - How to manage the process of updating parameter files and settings if we don't use a script that we share? 
      - EITHER make a branch with the parameter file on it instead of pointing to a random parameter file. 
      - OR use the modify param files tool to make changes firectly to the parameter file. 
      - In principle both of these are better than pointing to a file that you have modified in your workspace (this causes issues with moving between Olivia and Betzy). 
      - (this only applies to the FATES param file). 
      
   - Issues to address in Jessie's list. Moving issue to NorESM/CTSM  

- To Do 
   - Update ice parameter defaults. Matvey. 
   - Rosie to look at higher res output for NorSink. 

- OTHER
   - WIEMIP meetings. BVOCs and soils. 
   - No meeting next Friday. 

## August 28th 2026

- WINS
   - Fixed a bug in the land use drivers (special logic)
   - Ben has got a 5 degree 'NorESM' model with FATES running 
   - FATES is v popular in CLM. 

- NOT WINS
   - There is another bug in the land use drivers (Australia)
   - Time for supporting FATES activities is quite non-trivial. 

- PRs
   - Beta24: btran fix. Module fixes 
   - Make FATES_SECONDARY_AREA_ANTHRO_AP and FATES_SECONDARY_AREA_AP 'active' to allow the age structure to be diagnosed in the CMIP7/scenario runs. 

- Issues
   - Ice Sheet spin-up discussion: 
   - Carbon balance bug:https://github.com/NorESMhub/CTSM/issues/250 . Currently crashing TRENDY. 
   - Heiko CMOR issue: https://github.com/NorESMhub/CTSM/issues/252 (Heiko says he is maybe on top of this now)
   - Land use driver files
   - CMORization to dos? 
   - Litter pools vs. possible new spin-up. 
   - Anna Walsh Vilander (UiO) is coming at 10.45. Just to say hi. 


## August 14th 2026

- WINS
   - Lots of papers coming out of WIEMIP (in principle). 
   - Lots of people want to work with CLM-FATES... 
   - Land side of next tag (beta23) done now

- NOT WINS
   - Shelby has gone back to the US. 
   - Erik leaving to DNT (work on NCS-REVISE?) 
   - Perhaps too many people want to work with CLM-FATES... 

- PRs
   - Next tag - changes from upstream (mostly BFB) 
   - Land Use tools PR. 

- Issues
   - CMORization - maybe easiest to fix on teams? Maybe in a special thread to make it easier to track? 

- To Do
   - Rosie - tell Ryan that Erik is leaving. Sort out handoff. 
   - All - iterate on the CMIP google sheet. 
   - Marit - land use PR. Need to remove the unnessecary variables. 


## August 7th 2026

Maybe a short meeting as we already had a meeting on Tuesday? 

- WINS
   - NorESM tuning maybe decided?
   - NextGenC annual report 

- Issues
  - **Essential Model Documentation for CLM-FATES**
     - Example entry for [JULES](https://github.com/WCRP-CMIP/Essential-Model-Documentation/blob/src-data/component_config/land-surface_jules-gl9_h113_v117.json) 
     - Example vertical grid: [117](https://github.com/WCRP-CMIP/Essential-Model-Documentation/blob/src-data/vertical_computational_grid/v117.json)
     - CLM is currently missing a vertical grid description. 
     - Rosie to email Mats and Will to discuss. 
 
   - Update on the land use bugfix testing... (still getting the tests to work).

- PRs

- Tuning 

- To Do.  (from Tuesday)
   - Kjetil starting full output run today. 
   - Rosie. Mats/Will email. Secondary forest outputs in [PR243](https://github.com/NorESMhub/CTSM/pull/243/changes). 
   - Jessie WIEMIP runs (no fire, maybe some additional 1%CO2 climate runs).  https://wiemip.github.io/progress-tracker/ 



## August 4th 2026
(catch up after summer) 

- WINS
   - Jessie running WIEMIP overshoot scenarios and CMORization happening easily :D 
   - Land looks OK in the coupled simulations. Also model is warming now, which is good.
   - Kjetil has TRENDY runs up and running :D Including the fast LU drivers generation. Currently at 2 degrees.  Running on Olivia. 
   - Land didn't crash the coupled model over the summer.   TRENDY running with the new parameter file. Possibly could do a 1% CO2 run with that to see what the new parameter files do. 

- NOT WINS
   - Still doing NorESM tuning stuff. 
   - We still aren't 100% sure we can do the historical runs. 
   - Litter pools very large in the 1% CO2 run in WIEMIP. 

- Issues
   - CMORization - Marit has made a nl flag to adapt the outputs to different contexts. 

- PRs. 
   - Parameter file [PR](https://github.com/NorESMhub/CTSM/pull/243)
      - Tests hanging on Olivia likely because the input data got wiped over the summer. 
      - Tests pass on Betzy OK. Maybe proceed without spending too much time on Olivia. 
      -

   - Strategy for robust FATES land use code updates (needs tests to be working)  
      - Pre-alpha tests crash for these PRs 

- Tuning of NorESM
   - Two candidate model runs at present [486](https://github.com/norESMhub/noresm3_dev_simulations/issues/486) and [487](https://github.com/norESMhub/noresm3_dev_simulations/issues/487) 

To Do 
   - **Marit/Mariana (Matvey?)** : breakdown the landuse PRs into finer phases to discern which of them breaks the alpha tests 
   - Get parameter file into Beta23. 
   - Getting aux-clm tests working on Olivia. 
   - **Kjetil** doing TRENDY - maybe start the 1 degree in parallel. Maybe 1 deg CO2 increase at the end? 
   - **Jessie** - WIEMIP and AI4PEX. (TRENDY- S3, potential vegetation. and kill all trees in 1950. At 2 deg)  
   - Running NorESM outputs through CMORization suite
   - **Rosie** - looking at demographic data sets for NextGenC [discussion here](https://github.com/rosiealice/CICERO_CLMFATES_projects/discussions/51)  and? 
     Look at land-use PPE. 

   - Compute hours. 
Things that should be on the CICERO account. (not in INESII or NorESM4CMIP7) 
   - NCS-REVISE (Adele's simulations and other simulations) 
   - WIE-MIP (already charging to CICERO accounts) 
   - TRENDY (running now)
   - NorSink ()
   - NextGenCarbon ()

##  June 25th 2026

WINS 
- WIEMIP historical run running :) 
- progress on cleaning up small patch sitution
- promising lead on water balance error. 

NOT WINS
- crash in H scenario 
- very high uptake in 1% runs in coupled mode. - probably due in part to not equilibrated spinup. 
- quite high uptake in 1% runs in WIEMIP runs. but also high climate sensivity. 

- Issues
   - Water Balance error
   - Crash in HL/small patch issues
   - Anything else crashing the model? 
   - issue with >1 PFT on patches. 

- Biases
   - High CO2 response - maybe just have to live with at this point. Did we turn down the size mortality in favour of background mortality? 


## June 19th 2026

-WINS 
   - Emissions driven simulation looks pretty good!
   - WIEMIP 1st set of simulations complete :)
   - Marit figured out lots of stuff related to small numbers
   - Kjetil warmed up the land successfully. 
   - Nearly able to CMORize WIEMIP output :) 
  
- NOT WINS
   - Complicated bug PR situation
   - ? 

- PRs 
   - Need to make PR for parameter updates
   - Need to review PR 66
   - Storage grazing on hold for now. 
   - 

- Issues
   - There are lots of issues in the list of issues... 
   - Jerry's issues with CO2 variables. 
   - Water balance bug update. https://github.com/NorESMhub/CTSM/compare/noresm...rosiealice:ctsm:fix/root-sink-transpiration-balance?expand=1
   - Land use files. 

- Biases
   - Adjusted L2FR and fire and root profile depth slightly to help Amazon. https://github.com/NorESMhub/CTSM/issues/230
   - Diagnostics for coupled run with this adjustment. 

- Summertime? 

## June 12th 2026

- WINS 
   - WIEMIP C4MIP-type runs (constant LUC) completed
   - Found a way to tune the fire down
   - Kjetil found a way to warm up the land. 
   - Workflow for making landuse files now online. 
   - Emission-driven simulations running out of the box, gone for 60 years :)
   - ne30 restart crash https://github.com/NorESMhub/CTSM/issues/236 resolved. 

- NOT WINS
   - Lots of crashes
   - S. Amazon unhealthy 

- Simulation status: 
   - ne16 CPLHIST spinup. To be restarted? 
   - NCS-REVISE PPE: all but one crashed. 

- Issues
https://github.com/orgs/NGEET/projects/20
   - Water balance error: https://github.com/NorESMhub/CTSM/issues/229
   - 2015 error: Jessie testing with new landuse files at f19. https://github.com/NorESMhub/CTSM/issues/231 We don't know if it will be triggered in ne16. 
   - fragile restart errors : https://github.com/NorESMhub/CTSM/issues/231
   - carbon balance error. : https://github.com/NorESMhub/CTSM/issues/232

   - What shall we ask Adrianna to work on 


- Biases. 
   - cold land
   - amazon LAI: https://github.com/NorESMhub/CTSM/issues/230
   - fire. 

TO DO 
- Jessie: Testing new LU files for Make crash script for carbon balance to send to adrianna. 
- Rosie: Water balance error. Update crash script and push to GH
- Kjetil: Historical ne16 CPLHIST to see if it hits the 2015 bug. 
- Matvey: 2015 bug. 

## June 5th 2026
- WINS 
   - 2/3 last weeks bugs gone away
   - PPE running

- NOT WINS
   - 2 of the PPE members crashed with a (10^-5) water balance error. 

- Simulation status: 
   - ne16 CPLHIST spinup 
   - NCS-REVISE PPE
   - WIEMIP historical 

- Issues 
   - **Divide by 0 crash**:  https://github.com/NorESMhub/CTSM/issues/222   Matvey will make a PR on this.  
   - **New water balance issue**. May or may not be the same problem. Jessie looking at the cohort properties. 
   - **Assess impact of grazing of storage pool:** https://github.com/NorESMhub/fates/pull/62 . 
   - **Patch fusion**: https://github.com/NorESMhub/CTSM/issues/223 - marit has made a PR to the land use tool that removes some littler patches. Currently 10^-18 is threshold. Current files have 10^-25. 
      - 1. Test the existing 10^-25 file in historical period - LU PPE is already doing this :) 
      - 2. Make a file that gets rid of patches that are smaller than a bigger number, like 10^-5 and se what happens. 
   -** SMP drought phenology issue.**  This is fixed but... Needs answers testing. 
   - **LH_LU type history **variables don't work and we won't fix this as it's too annoying. 
   - div 0 error: https://github.com/NorESMhub/CTSM/issues/222 fixed with PR64. 

- PRs
   - Compsets PR.https://github.com/NorESMhub/CTSM/pull/224
        - Need to check that this creates the right lnd_in setup:
        - Check out the compsets PR 
        - Make a case and compare it to one where everything is set correctly. 
        - Kjetil to send the latest setup as a case directory. 
  - Make a PR to CDEPS to set the right CO2 file?  
 
- Biases
   - Albedo
   - Amazon in coupled run. 

- To Do
   - Marit: Make landuse file with large threshold
   - Matvey: Make /0 PR, SMP bug, 
   - Jessie: Run grazing check. CDEPS PR. Water balance issues check. 
   - Kjetil: Make 'definitive' run for Metvey to check setup. Move LU files. 
   - Rosie: Continue /0 investigation to look at additional termination statement. Investigate water balance issues. 0 cohort patches.  Look at albedo diagnostics. Look at why Amazon LAI is too low now. 

## May 29th 2026
- WINS
   - Jessie Submitted NCS-REVISE LU PPE
   - Matvey made compsets work on Olivia

- NOT WINS
   - Too many edge-case bugs! 
   - Some of the landuse flux variables in FATES don't pass ERS tests. 

- Issues
   - Water balance: https://github.com/NorESMhub/CTSM/issues/218 and https://github.com/NorESMhub/fates/pull/61 
   - Divide by 0 canopy_area: https://github.com/NorESMhub/CTSM/issues/222 and https://github.com/rosiealice/fates/tree/canopybugfix.
   - Patch fusion: https://github.com/NorESMhub/CTSM/issues/223 
   - Data request. 


- Simulations running: 
   - ne16 spinup running with beta16 (CPLHIST)
   - NCS-REVISE PPE
   - WIEMIP historical (crashed?) 

- Outputs:
   - Look at CMOR/output namelists. 
   - PFT output for CLM variables. 

- Compsets update?
- Emission driven test script? 
 
## May 22th 2026
- WINS
   - We now have the WIEMIP data and it is working :)
   - Started transatlantic FATES calls (any follow up?) 

Spin-ups running. 
   - ne16 spinup running with beta16 (CPLHIST) 
   - f19  spinup running with CRUJRA (NCS-REVISE)
   - f09  spinup running with CRUJRA for WIEMIP (no landuse, some special forcing) 

- NOT WINS
   - Still water balance error
   - Rosie has lost (all) her hearing devices...
   - 

- PRs

- Issues
   - Look at CMOR/output namelists. 
   - Water Balance error
   - Action emissions-driven script 



## May 13th 2026
- WINS 
   - R&J now have access to derecho and drivers for WIEMIP :)

- NOT WINS 
   - Betzy is down...

- Spin-Up
   - Has done 200y.  VegC is stable/slightly declining after 75y. 
   - Should we artificially bump up the Anterctic snow hole?  Using a previous spin-up? 

- PRs/code update status. 
   - Matvey working lots on compsets and defaults. https://github.com/NorESMhub/CTSM/pull/198
   - PR to ESCOMP to fix FATES tests that modify parameter file. 
   - CISM: cannot test properly. CH4 balance does't work. 

- Assess Soil C parameter changes. https://github.com/NorESMhub/CTSM/issues/183
- Water balance bug strategy. https://github.com/NorESMhub/CTSM/issues/218
- CMORization - CMIP, WIEMIP. Need to have CMIP7 usermods for the output. Marit testing the output lists. Matvey will add these to the compsets when ready. 
- Emissions-driven run script - can we make it ourselves?  Abby's emission driven tutorial? Make a script, share among ourselves incl. Mariana, maybe Dirk, and then share and then send to Jerry. Matvey making a [PR](https://github.com/NorESMhub/CTSM/pull/198) with the right compset. 
- Should we make an issue around the size of the fates restart files on the NGEET repo? we need to pay for storage. Compression scripts don't work on FATES files? 

## May 8th 2026
- WINS
   - Beta16...
   - Historical carbon cycle looks a lot better. 

- NOT WINS 
   - Historical run crash. 

Issues 
   - CMORization for non-CMIP runs (WIEMIP). 
   - Access to derecho to get at WIEMIP drivers?

- To do:

## April 24th 2026

- WINS
   - Beta14 probably done :)
   - Drydep bug apparently not a massive disaster
   - CTSM FATES-CN coupling almost merged :) 

- NOT WINS
   - Albedo bias in grasslands wrt CESM3 and obs. 
https://docs.google.com/presentation/d/1P0trCuWD24GRVHbVtgzrLwFCkchT9gkOCAngyQ-34dY/edit?slide=id.g3979cd7d399_3_0#slide=id.g3979cd7d399_3_0
   - Testing issues
   - Issues getting historical simulation to run 

- PR's 
   - FATES initialization PRs from Matvey (which we need to have soon) and Ryan (which we maybe don't). 

- To discuss:
   - Need to create land_tuning mode for controlling CMIP7 compsets. x 
   - Historical simulation crashes. x 
   - Stray missing variables in f_incl statements. 

- Diagnostics
    - Gregoire's workflow issue 
    - Rosie write access to ilambroot dir x

- To do:
   - Rosie:  Age class diagnostics. ECHOSAT. 
   - Kjetil: Start ne16 spinup/historical with Beta14 CPLHIST
   - Jessie: Review https://github.com/NGEET/fates/pull/1550 . 
        Start ne16 spinup/historical with Beta14 CRUJRA 
   - Matvey: Beta15
- Matvey will make two compsets for i1850 and . Based on input from the scripts Kjetil and Jessie will look at prior to beginning the spinup. 
- Resolve issue with tiny patches. We are unsure how to do this. Maybe ask Charlie & Ryan. 
   - Marit:
   - Mariana

COMPSETS;
- alias -sets up the long name from the short name. In config_compsets.xml


## April 17th 2026

WINS
   - Discovered drydep and drydep-restart-timing bugs. 

NOT WINS
   - Existence of drydep bug. 
   - Ongoing complexity with spinup/restart compatibility. 
   - Issues getting historical simulation to run 

- Issues
   - Random crashes in https://github.com/NorESMhub/noresm3_dev_simulations/issues/395 need to run w/ DEBUG

- Plan for freezing development
   - **alpha14**: https://github.com/NorESMhub/NorESM/issues/786
   - **alpha15**: https://github.com/NorESMhub/NorESM/issues/795

- Ongoing simulations:
   - postAD spinup for CPLHIST from 'ncsrevise' branch. 700 year in: https://github.com/NorESMhub/NorESM3_land_only_dev_simulations/issues/103
   - Historical transient CPLHIST 'ncsrevise' branch. Ongoing. : https://github.com/NorESMhub/NorESM3_land_only_dev_simulations/issues/104
   - Kjetil: Testing drydep bug fix in coupled config:    https://github.com/NorESMhub/noresm3_dev_simulations/issues/395 

- Planned simulations:
   - Waiting on beta15 to start 'proper' CPLHIST spin-up. UNLESS the one we have works OK with beta15. 
   - Possibly run new soil Carbon parameters. 
   - WIEMIP: f09 grid surface datasets made by NCAR
   - AI4PEX: not working in historical. Going to use old historical simulations. plan to wait for beta15.  
   - NCS-REVISE PPE: plan to wait for beta15.  

- Issues & tuning. 
  - Make CTSM parameter file with Linnea updates?

- Diagnostics
   - Need to make albedo work out of the box. 
   - fire emissions. 
   - Plot out other soil carbon diagnostics. 

TO DO 
Rosie:  fire emissions diagnostics. (message Gregoire on status) x
        review PRs etc.  
        compare FCO2 with CESM 
        make a mortality gif. x
Kjetil: plot the historical simulation when it is done on Monday. 
        soil carbon diagnostics. 
        
Marit:   Go to CMIP7 workflow meeting!
         Do CMIP7 workflow 
Jessie:  make plots of mortality for FATES. 
         go to AI4PEX meeting! 
Rosie : Jessie: CMIP variable requests. 
         
Mariana: bugs! Ocean history output. 
         Do CMIP7 workflow w/ Marit. 
Matvey: work on beta14 & 15!



## April 9th 2026
WINS
- We have managed to not fiddle with the parameter file for a whole week. 
- Jessie has simulations running on Olivia and appear to go faster. 

NOT WINS
-  bug still prohibiting emission-driven runs.

- PRs:
   - Grazing logic parentheses. 
   - Change to json parameters? 

- Issues:
   - Emission driven crash: https://github.com/NorESMhub/CTSM/issues/207
      - Jerry's emission driven run crashes 70y into the simulation. 
          - crashes on ERROR in TwoStreamMLPEMod.F90 at line 392"
      - Matvey cannot reproduce the bug outside of Jerry's case. 
      - Jessie's run crashed with ERROR in TwoStreamMLPEMod.F90 at line 1587. And then ran when it was resubmitted. 
      - We need to make a proper pre-industrial and historical emission driven simulation case. _%bprp 
      - 
      - Alok's issue with yearly boundary restarts. Mariana will discuss with this. She needs Kjetil's restart file to help debug this. 

   - CMIP7 data request/CMOR process. Meet on Tuesday afternoon to discuss. 
   - Spinup status for beta13 (Kjetil). 
   - TRENDY compset - Jessie cherry picked commits to handle radiation streams and it crashes in CDEPS when trying to accept separate diffuse and direct radiation. Mariana will make changes on NorESMhub CDEPS and eventually push these to ESCOMP so we can all use the same TRENDY compset in the end. 
   - Config_component needs changes in CTSM.   

- Biases: current i2000 case in [here](https://ns9560k.web.sigma2.no/datalake/diagnostics/noresm/rosief/grazing_ppe_49/OBS_comparison/ANN/). 
Fire is still probably thw worst thing, but no plans to calibrate this pending the outcome of the landuse PPE. 

- Simulation plans.
   - PPE spinup running but needs to switch back to betzy when olivia goes down. Takes about 100y/d when all is good. Matvey thinks that changing the PE layout will speed things up. These will come in by default in a later tag. 
   - Kjetil's simulation was running on betzy before it shut down (400y into post-AD) but we have a restart file that we can see from 10 years pAD.
   - We can use this restart file for both Mariana's tests and for the emission driven run. 



##  March 27th 2026

WINS: 
- Grazing no longer killing everything. 
- Discovered the rangeland bug before it's too late. 
- NorSink meeting & Nordic FATES simulations successful. Ryan onboard with FATES-norway effort. 
- Sassan Saatchi has sent new biomass maps of the Amazon. 
- Gregoire/Zosia developing new fire metrics. 
- Erik has Hilda+ and LUH2- need to have a meeting about how to convert between them and run FATES. 

NOT WINS: 
- Discovered the rangeland bug - need to redo simulations.. 
- Restart error in emission-driven mode.

- PRs:
   - [parameters](https://github.com/NorESMhub/fates/pull/52)
   - [grazing logic](https://github.com/NorESMhub/fates/pull/55)
   - [landuse pft map bug](https://github.com/NorESMhub/fates/pull/56)
   - CTSM-upstream updates? Is there a way that we can avoid getting the json parameter file updates? It seems risky to change the parameter file setup at this point...   (primarily because it will break everyone's workflow and this is not a good time to break everyone's workflow). 
   - Land use clearing logic - do we need this to come in ahead of the json file update?  It is quite a big change (code, parameter, namelist) but doesn't change answers in the spin-up. https://github.com/NGEET/fates/pull/1489

- Issues:
   - Ada's concerns about land temperature?
   - Status of PPE
   - CMIP7 data request/CMOR process 
   - Jerry's issue. Do we need to have an emissions-driven script to check. 

- Biases: current i2000 case in [here](https://ns9560k.web.sigma2.no/datalake/diagnostics/noresm/rosief/grazing_ppe_49/OBS_comparison/ANN/). 

- Simulation plans 
   - Spinup



## March 13th 2026

WINS :)
   - Restart bug fixed!
   - 80 years run in Nordic grid. 

NOT WINS :( 
   - Branch/hybrid confusion. 

- PRs
   - Grazing logic : will try and bring in early next week. https://github.com/NGEET/fates/pull/1489
   - 95th percentile PR is now on NGEET/main. https://github.com/NorESMhub/fates/pull/40
   - UserMods PR : needs some work - relevant to CMORization process. 
   - Parameter updates 

- Issues
   - CMORization - now have the yml converter that digests the excel spreadsheet and feeds into the CMIP prep tool.
   - Need to add some different size class bins. 

- Biases
   - Low crops: https://docs.google.com/presentation/d/1zZnrO8dxBr5j0gssyvZzpAy18S-pAiddXyIve6XaXk8/edit?slide=id.g3cf59f661d4_0_104#slide=id.g3cf59f661d4_0_104
   - Biomass biases : https://github.com/NorESMhub/CTSM/issues/205

- Misc 
   - Linus Bockenhoff visit on Monday. Rosie to make an invite. 
   - INES II paper planning. Overview of NorESM incl. C cycle (Ada), FATES-NorESM (Rosie)
   - NEED TO START LAND SPINUP ASAP. 
   - Ryan speedup project
   - Fire emissions 
   - Gregoire's progress on fire diagnostics. 
   - Age class diagnostics - add extra age class outputs and then put those into the DBEN simulations.  
   - BVOC emissions - should we shift to LPJ-GUESS method which is more physiologically based, 

## March 9th 2026

- Recap of simulations and timeline. 
   - Need to have new spinup going by the end of this week? 
   - Landuse PPE
   - Running on Olivia. Has a hanging issue. Kjetil doing diagnostics to check that Olivia and Betzy produce comparable results. https://ns9560k.web.sigma2.no/datalake/diagnostics/noresm/kjetisaa/LandSimulations/i1850.ne16pg3_tn14.ctsm5.4.002_noresm_v3.CPLHIST_postADspinup.Olivia.2026-03-06/

- PRs
   - Timeline for the usermods PR? https://github.com/NorESMhub/CTSM/pull/198 - we think we can add things once the PI control is going but still would be good to get this out of the way. 
   - Land-use output PR nearly done on NGEET https://github.com/NGEET/fates/pull/1536
   - Clearing logic still stuck. https://github.com/NGEET/fates/pull/1489

- Issues
   - Adrianna's crop LU tile issue and low crop GPP: https://github.com/NorESMhub/CTSM/issues/202 
   - Historical land use emissions discussion: https://github.com/NorESMhub/CTSM/issues/201
   - CMIP7/CMOR prep (Mariana) Going to use Jim's tool. Which depends on this yaml file

- Diagnostics 
   - Forest Age data product/deliverable. https://github.com/NorESMhub/xesmf_clm_fates_diagnostic/issues/75

- Misc
   - Need to think about a way for single site simulations to be set up and a forum for discussing them (Jeanne, Betty, Anna etc.) Betty has a setup for this that runs on th preproc queue that will only run 10 simulations at once, but maybe this is OK for Jeanne's SP simulations



## Feb 27th 2026

WINS
- Restart bug vanquished!
- Heroic sorting out of NBP outputs in time for LMWG seminar :)
- FATES simulations apparently contradict the received wisdom of the GCB/TRENDY ensemble.

NOTWINS
- FATES simulations apparently contradict the received wisdom of the GCB/TRENDY ensemble.

PRs
   - Updated usermods
   - Bug fix https://github.com/NorESMhub/fates/pull/54
   - HF update. https://github.com/NorESMhub/fates/pull/50 merged on NGEET side. 
   - Land use output super PR (https://github.com/NGEET/fates/pull/1536)
   - Land use clearing logic https://github.com/NGEET/fates/pull/1489
   - Parameter updates. This on! https://github.com/NorESMhub/fates/pull/52

Issues
- Crop parameterization?
- Linnea soil carbon idea
- Carbon budget closure. Kjetil to double check. 

Biases
- Carbon budget!

Misc
 - CMIP data request. https://github.com/NorESMhub/CTSM/issues/188
    - CMORizing data will be done with Jim's tool. 
    - Marianna will sned us a link to the yaml file that will be in charge of the land conversion. 

## Feb 20th 2026

- WINS
   - BVOC plots working 
   - Jan Ivar successfully ran Nordic ERA5 region.
   - Jessie had an excellent CLM hut trip. 
   - Mariana has permenent residency AND is going to Copenhagen :)

- NOT WINS
   - Restart Issue. 
   - 

- PRs
   - HF mortality - being reviewed on NGEET side. https://github.com/NGEET/fates/pull/1533
   - Land use variables: https://github.com/NGEET/fates/pull/1535
   - Jessie's parameters https://github.com/NorESMhub/fates/pull/52

- Issues
   - 18 month emissions jump - is this a land issue? Apparently not... 
   - Restart issue. 
   - Crop PFT does not have any plants in it. Rosie to ask Charlie what to do.... 

- Biases
   - GPP : https://ns9560k.web.sigma2.no/datalake/diagnostics/noresm/rosief/i2000.ne16pg3_tn14.fatesnocomp.noresm3_0_beta11.CRUJRA.14hlmpft_LUCy2k_2000FSx16pft_14fpft.2026-02-19/OBS_comparison/ANN/

   - Feedback for Øyvind on beta01

- Run Status and Plans 
   - PI control before April 1. 


- Misc
   - Need to fill in driver resolution for the WIEMIP table: https://docs.google.com/spreadsheets/d/1HC5dopfePWRsw7y63REKAMvKff9eoMH8G1uqxheuGP0/edit?gid=0#gid=0 
   - Hours request for Ane. 
   - Issues on output variables for CMIP data request. 
   - Still working on the usermods PR. 

## Feb 13th 2026

- WINS 
   - Size structure and biomass all looking better
   - Historical transient run looking OK

- NOT WINS
   - Ongoing confusion wrt land use. 
   - Restart file in PPE member. 

- Run Status and Plans 
   - **What is on the critical path to final version? **
      - Merge in Jessie's ENT parameter changes. 
      - Sort out crops
      - ...

- PRs
   - Hydraulic Failure: ttps://github.com/NGEET/fates/pull/1533
   - ENT allometry updates: https://github.com/NorESMhub/fates/pull/52

- Issues
   - Crops. Summary of status here:
https://docs.google.com/presentation/d/1VjqXmpNuhvzaI4RMapheKctD8wzVPlusgQyXqQka67s/edit?slide=id.g3c7b38d67c1_0_62#slide=id.g3c7b38d67c1_0_62

- Biases
   - Still high GPP over the arctic. Is this causing v high global totals? 

- ERA5: Jan Ivar working through some issues with nans in thedrivers.... 
     

## Feb 5th 2026


- WINS
   - Jessie found that minor changes to AGB1 that Adrianna had investigated cause the size class structure of ENTs to be much improved (from the obviously wrong condition of having only 0-5cm trees. 
   - More gifs, and wins from previous gif making :) 
<img src="https://github.com/user-attachments/assets/6a286ae0-c9a4-4acd-a52d-f06481cc400b" width="400" alt="A smaller image" />

   - Fire emissions diagnostics implemented (Marit) 
   - Jan Ivar/Matvey/Mariana did a load of troubleshooting on the Nordic ERA5 drivers :)

- NOT WINS

   - Adjusting the AGB1 size structure means we need a new spinup
   - Discovered that we are using the wrong surface dataset for the ne16 runs
   - Issue with crops in PFT file. 

-Run status and planning
   - Need to redo the spinups with better size structure for ENTs. 
   - Did the other spinups/transient simulations run? Did we look at them yet? 
   - Try 4x5 to see if it is faster/cheaper.

- PRs
   - CTSM updates status? Matvey in process of bringing this in. Need to update json file with NorESM parameters. 
   - Need to make a parameter file PR. 

- Issues 
   - Olivia? Supported in beta11. Is it more efficient for running single site simulations? Need to have some advice on how to run single sites most effectively. 
   - Higher dimensional outputs for operational runs. 
   - CMORization update (Rosie) 
   - fsurdat 78pft question. 
   - Carbon balance update (Kjetil). 

- Notes on biases
   - LAI bias from size structure adjustments. 
   - China bias? 
   - Biases in 1deg and 2deg runs with different surface datasets? 

-  Diagnostics
   - BVOCs (Adele) https://github.com/NorESMhub/xesmf_clm_fates_diagnostic/issues/51
   - Fire emissions.  (Marit/Zosia)  https://github.com/NorESMhub/xesmf_clm_fates_diagnostic/pull/61
   - Canopy height? (Jessie) 

- Other (longer term simulation planning) 
   - What to do with new Nordic domain simulation capabilities. 
   - Land simulation planning spreadsheet here: https://docs.google.com/spreadsheets/d/1PvyyoDf3DGd-aNHNz9VfC0E7Y_baQm_WNJrQeFVkvhI/edit?gid=1475145584#gid=1475145584]
 


## Jan 30th 2026
- WINS
   - Fix to water balance error, LAI biases for ENTs and C4G. Boreal and Eastern US biomass looking OK 
   - Jan Ivar+ made lots of progress on ERA5.
   - Parameter file sent to NCAR (thanks Jessie) and integrated into NorESM/FATES (thanks Matvey) 
 
- NOT WINS? (for the sake of balance)  
   - Still have CO2 imbalance problem in NorESM. Not done much testing in emission-driven mode. 
   - 1 deg model very cold, affecting boreal forest and presumably SoilC spinup 
   - My run crashed last night for y2000 land use spinup with a lot of  max rss=488808448.0 MB statements. https://github.com/NorESMhub/NorESM3_land_only_dev_simulations/issues/98
   - China biomass still too high maybe perhaps. 

-Run status and planning
   - New CPLHIST spinup started (Kjetil) 
   - New CRUJRA historical transient (Jessie)  
   - Coupled spinup running with updates as far as the BTRAN fix?  (Kjetil). Possible increase in climate variability from the BTRAN modification for BETs.  
   - New coupled PPE run and ready to look at (Marit/Herman/Johannes)
   - **What else do we need to do? **

- PRs
   - CTSM updates status - more to come but not today.  
   - Excess ice fix & CDEPS tbd today. Before starting spinup. 

- Issues
   - Carbon balance - (Kjetil). Maybe need to add the seed mass and leaching flux. 
   - CMORization table (discussion point). 
Main table
https://docs.google.com/spreadsheets/d/1XUdCTl1zKsWi_yTvMZqsMtBnnUPIhIeTPVSLHgL0Hdo/edit?gid=1341553017#gid=1341553017
Land table
https://docs.google.com/spreadsheets/d/1ykKMq1_sN8NlUhaApLvadfwKUiU7-ahElo4G6Qmr688/edit?gid=1341553017#gid=1341553017
   - CMORization process- maybe use the NCAR CMOR prep utility? Jan from MetNo has been looking at this. 
   - ERA5 forcing - status and do we need to use CTSM5.4 surface datasets vs CTSM5.3?  Maybe do make the CTSM5.4 datasets to check if these are more compatible with the 5.4 PR code. 

- Notes on biases
   - Chinese imaginary ENT forest is still too productive. Maybe reinstate the temperate boreal needleleaf PFT? And change the turnover parameters (and maybe allometry? (jessie) 
   - FIRE - is not very skillful. Not sure if we have time/energy/sufficient data to fix it. 
  
-  Diagnostics
   - How to make a new region? .nc file in the repo. Marit has a script to modify it. 
   - Axis limits for comparison plots. - Rosie make an issue. 
   - Jessie's Amazon biomass products?
   - Zosia making new CLOSS diagnostic. 
   
- Misc  
   - What to look at when we look at the secret PPE? 

## Jan 23rd 2026

 - Jan Ivar's issue with the ERA5 forcing: 
   - 0.1 degree grid for Norway for NorSINK project etc. 
   - Testing - surface data and mesh file with the normal forcing data. 
   - ERA5 land data converted into normal CLM forcing format. 
   - Run currently crashes after about 4 mins with no relevant error messages. 
   - Opens first forcing data file & crashes.
   - Has Iris done this successfully? Maybe memory issue? 
   - How to make workflow repeatable etc. 
 
- PRs
   - Matvey will pull from ESCOMP before the next coupled tag. This will include the .json parameter file. 
   - We should make a parameter update PR for the current tweaked parameter state. 

- Issues
   - Shift to new CPLHIST forcing. https://github.com/NorESMhub/NorESM/discussions/764. (this is for 1deg).  Need to test the impact of the new forcing. AND make some new 2deg CPLHIST forcing. (Kjetil will do that).  Need to use NorESM/beta10 checkout as CTSM will not work. 
   - Water Balance error. 
     - Adriana says they were hitting it before. Need to ping her on the issue after we put all the details.
     - Happens when QVEGT goes to 0 suddenly. Why is the drop so sudden? Why doesn't SMP respond to BTRAN? What happens with on land use change? 
     - 

- Diagnostics. 
   - What should the default .json file be? 

- Misc. 
   - CMORization update/dicsussion. 

- Biases
   - LH - if the BET medlyn slope is shifted to 3.25 the bias is mostly NOCOMP and forcing related, and thus a little intractable. 
   - Biomass - 
   - Fire? -  generally too high outside of the C Africa. Maybe a mini-PPE. 

- Coupled simulation status. Timelines. 

- Fates paramfiles for NGEET/ESCOMP.
   - This is not yet ready but likely will be in 2 weeks or so. 
  


## Jan 15th 2026
- PRs
   - Jessie's height PR still tbd. https://github.com/NorESMhub/fates/pull/40

- Issues
   - Crash in Water Balance error at beginning of historical simulation. 
     Jessie's issue here. Also links to previous issues. https://github.com/NorESMhub/CTSM/issues/186

   - CMORization. 
https://docs.google.com/spreadsheets/d/1XUdCTl1zKsWi_yTvMZqsMtBnnUPIhIeTPVSLHgL0Hdo/edit?gid=1341553017#gid=1341553017
Rosie to continue process and make an issue about the issues with the land outputs. 

   - Regridding of output for CMORization 
      - Marit & Mariana discussing this offline. 
      - ...and they have made a new noresm_pyregridding package to do all of the things. woo.  
      - Land output on the SE grid should be retained. 
      - Raw output - SE timepoint.  ----CMORization-----> 1 var 1 file with timesteps. Where does the time concatenation happen? 

   - Regridding land mask issues for obs comparisons in diagnostics package. 
      - https://github.com/NorESMhub/xesmf_clm_fates_diagnostic/issues/52
      - Jessie has tested a fix for this that multiplies the model output by the land frac and this looks promising. 

- Biases
   - New timeline for bias corrections:  
       - soilC - maybe extend this analysis or parameterization into the bottom left of this figure https://docs.google.com/presentation/d/1cyT6C82dEoXenx4AvJsvHto76KcoVcQWv0xjEyDlNkI/edit?slide=id.g3b193e1c7b5_0_21#slide=id.g3b193e1c7b5_0_21

       - vegC - Issues with the conversion of biomass data products. Jessie will make two biomass (total and AG) classes in the ilamb config. 
       - latent heat . https://github.com/NorESMhub/CTSM/issues/180. Kjetil will reduce the dsl_init to 0.7 in the coupled run. 

- Other
   - Restructuring of meetings to accommodate more broad science focus? 
   - Maybe have 1.5h with SE at beginning? 
   - Maybe have two meetings? 
   - We decided to mull this over a bit more. 

   - Jan Ivar 
      - ERA5 input files have some interesting edge cases. 
      - Spatial domain contain Norway & river basins extending outward. 
      - Comparing with CRUJRA data 
      - Need to be converted into the right input formats
      - Is there QAQC checking? 
      - Account number - Check in with Ane on the possibility of having a CICERO account that has a web-facing folder. 


## Jan 8th 2026
- PRs?
   - Strategy to deal with ongoing CTSM tags which may or may not be important. Do we need a release/dev branch approach here?

- Issues
   - CMORization. 
https://docs.google.com/spreadsheets/d/1XUdCTl1zKsWi_yTvMZqsMtBnnUPIhIeTPVSLHgL0Hdo/edit?gid=1341553017#gid=1341553017
   - Regridding. 

What we want:  RAW OUTPUT -> REGRIDDED HISTORY FILES -> CMORized  Which of these do we delete?
Can we keep the the land raw history files?  It is important to trace causality between variables for interpreting behaviour at individual land points. 
F90 tool    :  RAW OUTPUT ->. CMORized regridded files. (** With no regridding...**) 
Jims tools  :  RAW OUTPUT -> CMORized regridded files (in run time.) **This is complex. **
  
   - Keith's dew stability issue (caused a crash in CESM) 
   
- Biases
Diagnostics and benchmaring from the CLM6 meeting, for reference.
https://webext.cgd.ucar.edu/I20TR/ctsm5.4.004_bgc_f09_131_HIST_ILAMB/lnd/_build_LMWG131_CLM5GSWP/
https://webext.cgd.ucar.edu/I20TR/ctsm5.4.004_bgc_f09_131_HIST/lnd/ctsm5.4.004_bgc_f09_131_HIST_1850_2023_vs_ctsm5.4.CMIP7_ciso_ctsm5.3.075_f09_124_HIST_1850_2023/website/html_img/mean_diag_LatLon.html

Bias issues: 
Too much LH in tropics: https://github.com/NorESMhub/CTSM/issues/180
Soil Carbon too low: https://github.com/NorESMhub/CTSM/issues/183
Veg Carbon too high: https://github.com/NorESMhub/CTSM/issues/182

- Other
   - NorESM tutorial 


- **28th Nov:** Need initial 1850 state 2deg spun up with CPLHIST
- 21th Nov: Need to start LAST AD and post AD spin-up process of final version. 120y/d for 2deg. 
   - Notes to self on 21st. Make sure we have changed land use classses, rangeland settings and land use defaults n 1850
- 14th Nov: Ideally have the CTSM5.4 code. Start test of current version with this codebase. 
      - CTSM5.4 conflicts in BVOCs main issue here. This needs integrating with NorESM/CTSM branch. Probably won't have this until the end of next week (21st). Need this for CMIP7 datasets.  
      - Land spinup might be 2x faster with the reserved nodes. 
      - Ocean BGC have also not started spinup, is likely limiting factor. Will take 40 days. 
      - 
- 7th  Nov: 
   - Start testing future scenarios with the landtest01 version. DONE
   -  Potentially start new landtest02 spinup based on results from landtest01. 
- 31st Oct. Will have CPLHIST. Start a spinup (landtest01) with best current version. Do full spin-up & historical run. With constant harvest and fire etc.  DONE

## Dec 19th 2025

- NCAR situation

- Plans and status of runs

- Tuning issues and mini PPE output. 

## Dec 12th 2025

- PRs
   - CTSM5.4: Matvey nearly done with 5.4 tag :) 

- Timeline for simulations. 
   - 2deg offline land spinup running. Restart files sent to Tomas. Beta07+ (ctsm only) 

- PPE diagnostics. 
   - Kjetil will send Marit .json file. 
   - 1 degree after 5.4 
   
- Calibration
   - Small boreal trees
   - 1850 soil carbon 

-Coupled PPE

- CMORization


## Dec 5th 2025

- Timeline 
   - NEW TIMELINE?
   - Monday- spin-up (1&2 deg) to Ada? Decide on tuning from PPE. 
   - PI control to happen in January. Ideally emission driven. 
   - Timeline of July 1st for having two scenarios. (whole process takes about 6 weeks at 2deg under ideal conditions. Ocean spinup takes another 2 months. )
   - CMORization. Need to have all the CMIP needed variables in time for the PI spin-up. 
    
   - Thursday meeting (11th) will decide on workflow for CMORization. 

- PRs 
   - Grazing flux - put on ice for now
   - [Status of PR 43 & 170](https://github.com/NorESMhub/fates/pull/43)
      - hopefully we will have ctsm5.4. This might not be compatible with restarts from pr170. (ctsm5.3.083) 
      - We will make offline spinup runs ASAP once Matvey has done PR170.   
      - Need to run the check FCO2 flux on the new runs. 
   - Discussion about what to do and what needs to be done) while Matvey is away. 
   - CTSM5.4

- Issues
   - Water balance error; only happens in full FATES. Mostly caused by the initial density being too high. 
   - z_avg for snow. 

- Calibration
   - Small boreal trees. Need to look at NPP allocation to figure out where all the C is going. 
   - Next PPE parameter space

## Nov 28th 2025
- PRs
   - Beta07/ nchill & parameters. 
   - CTSM5.4 

Issues
   - CMORization pipeline https://github.com/NorESMhub/NorESM/discussions/741
   - water balance error. 

Calibration
   - PPE discussion. 
   - Plans for assessment of sanity of land parameters. 

Status of spinup runs. 
- 28u 180y
https://github.com/NorESMhub/NorESM3_land_only_dev_simulations/issues/79

- 28v 90y 
https://github.com/NorESMhub/NorESM3_land_only_dev_simulations/issues/81
  

## Nov 21st 2025

- Timeline. 
   - should be about to start the final spinup... (but we don't have ctsm5.4 yet)

- PRs
   - Beta07?
      - Nchill limit change (look at impact on global model)
      - Parameter change for FATES (running 26n simulation to isolate changes.)
      - Roll back dmax changes? (look at impact on global model)
- CTSM5.4 plan?

- Issues 
   - Water balance error? 

- Calibration priorities
   - Boreal tree size
   - Grasses? 
   - NorESM PPE discussion 

- Ongoing Simulations  (**beta06** codebase) 
   - ne16  **beta06**: https://github.com/NorESMhub/NorESM3_land_only_dev_simulations/issues/78
   - ne16  beta06 + **beta07 params.** 
https://github.com/NorESMhub/NorESM3_land_only_dev_simulations/issues/79
   - ne16: beta06 + beta07 params + **nchill_fix**  
https://github.com/NorESMhub/NorESM3_land_only_dev_simulations/issues/74
   - ne16 beta06 + beta07 params + nchill_fix +  **dmax_revert** https://github.com/NorESMhub/NorESM3_land_only_dev_simulations/issues/75

 
New simulations?
- AD spinup cases? 
Beta03b  (stable one) does not have:

Parameters.
1) dmax parameter changes
2) cohort min height changes 

Defaults.
3) medlyn gs
4) fire 

Code changes. 
5) fco2 stuff
6) seed coldstart

Setup.
7) Initialization file change 

New runs to test:

Cascade of tests to locate the cause of the change in global temperature: 

- List of simulations ROLL BACK

*  1a) Beta06 code.  Beta06 parameters. (Øyvind's run) 
*  2a) Beta06 code.  **-dmax changes**  (Ada's run) 
*  3a) Beta06 code.  **Beta03b parameters**.
*  4a) Beta06 code.  **200yinitC** 
*  5a) Beta06 code.  **beta03 defaults** 
*  **6a)** Beta06 code.  Beta03 parameters. & defaults. (is it someone else fault)
- 
 List of simulations ROLL FORWARDS 

* 1b) Beta03b code.  Beta03 parameters. (stable run) Kjetil has this script. 
* **2b)** Beta03b code.  ****beta06 defaults** 
* **3b)** Beta03b code.  **beta06 defaults** **beta06 parameters**  (is it the code?)

6b) Beta03b code.  **beta06 code?** 

Notes: 
Beta03b = code from the beta03 tag for all components. 
'defaults' = namelist hanges to medlyn and fire

- Confirm that the old (beta03) restart does not work in offline beta06. 

## Nov 18th 2025
Biases in offine CRUJRA FATES
link to Jessie's transient diagnostics  (Beta04, more or less. CRUJRA, not using AD spinup)
https://ns9560k.web.sigma2.no/datalake/diagnostics/noresm/rosief/figs/ne16_transient_1900_rangeland_clearing.2025-11-16/OBS_comparison/ANN/
- GPP: low in C3/C4
- ET : highin tropics and NH. - roll back dmax changes? 
- LAI: BDT in Eastern USA. 
- LAI: low in semi arid areas. 
- NBP: Unknown 
- Biomass: not enough in tropical forest
- Fire: Too much fire in non-african places. 
- Snow: Too much snow in general but maybe not that bad. 
- Size distribution. 'OK' in 2000-2023 
- boreal forest is not growing fast enough. this is maybe a PPE?

Biases in online CPLHIST FATES
- BDT trees dying (maybe phenology)  - fixed with 
- Tropical forest oscillations. 

Actions
- Tropical forest oscillations. 
   - Rosie to investigate options in CPLHIST mode. 
- Boreal forest is not growing fast enough.
   - Seed allocation test. 
- BDT- rosie to report back on CPLHIST run with fix. 
- grass might be dead. e.g. in ireland. 
   - too much grazing. 
   - too much root turnover. 
- too much fire.
   -  cloud to ground forcing 
- Water balance error. 

 





## Nov 14th 2025

- Land ice discussion. 
   - Need to add some new glacier related parameters to new spinup runs. 
   - Link to LW downscaling issue https://github.com/ESCOMP/CTSM/issues/3467
   - Need new compset with Greenland and Antarctica. 
   - Michele will run some test simulations before Thursday and one of us will run land diagnostics. 
   - Possible snow parameters: 
      - thermal conductivity (Jordan vs. Sturm over glaciers?)
      - Snow density scheme (Leo van Kampenhout) CLM5 snow scheme vs CLM4 snow scheme. 
      - xdrdt snow aging parameter. 

- Misc science things. 
   - Visit from Simone Stünzi next week. 
   - WIE-MIP participation discussion. Rosie to pursue funding. 
   - GCB excitement. 
   - Next Monday UiO meeting? 

- Overview. Where are we wrt. the timeline? 

- PRs & code updates
   - FATES compsets for NorESM
   - Discussion on the CLM6-FATES release code 
   - beta06. has PR. Adds SPITFIRE_mode=4. Got rid of resistance bug. 
   - Ndep issue with Jorg? 

- Issues?
   - People who are running and have crashes. Jerry, Tomas, Oyvind. 
   - Charlie has changed the max patches settings in the parameter file for landuse. Need to test how this effects answers and logging. 

       - Turn off tiny patch logging logging thing. Jessie will make a PR to mute 
- Diagnostics?  
       - Update land use files? Switch defaults to turn on landuse. 
 

- Tuning 
       
   - Tracing of BDT crash in CPLHIST runs. 
   - How to test against GCB top-down constraints? 
   - Decide if we need to test any other configurations (biomass, soilC biases) 

   

- New simulations. 
   - Offline
   - Coupled



## Nov 7th 2025
-PRs
   - Medlyn  defaults.
      - We need to make a PR to change the default to Medlyn. 

   - Fire defaults 
      - spitfire_mode=4 works if added to user_nl_clm but NOT if it is changed in the defaults. 

   - RS endrun. 
       - https://github.com/NGEET/fates/issues/1487
       - We will comment this endrun out in beta05a and try to fix the underlying issue. 

-Issues. 
   - MEGAN resolution issue.
- Tuniing and Diagnostics

- Spinup Runs
    - FATES_NOCOMP compset exists and we should be using its alias.  




## Oct 31th 2025
- Updates needed/wanted for coupled model (high pri):
  - FCO2 as default output
  - FCO2 fix
  - Harvest bug
  - seed back init code
  - new param file (Rosie making PR). Fates params plus d_max and frac_sat_soil_dsl_init in clm param file. 
- CPLHIST spinup
  - Start a run over the weekend with 20yr CPLHIST and the new PR. 
- Look at the pool and flux balance check.    
  - Jessie working on this. Bigger task than we had hoped. 
- Create maximal diagnostics json file (rosie) and point scale output (Kjetil & Marit)
  - point script updated: [script](https://github.com/kjetilaas/Simple_Check_Spinup_Script/blob/main/Check_Fates_Points_NIRD_refactored.py). Marit will attempt to include in main diagnostics. 
- land use driver ready  
  - Produced, but not yet tested. 
- canopy resistance bug (FATES-SE call?) 
- Fire emissions! (mariana) https://github.com/orgs/NorESMhub/projects/6
- Suggested workflow for running NorESM:
  - Make issue, including version and namelist setup. 
  - Tag people from all components. 



## Oct 24th 2025

-PRs
   - most things integrate except for the seed bank initialization :)  Matvey will try and lake this a PFT dimension parameter. Not on bare ground. 
- Issues 
   - Harvest bug: Kjetil found the place that the bug is happening, resulting from inconsistant logic between forest age and young forest fraction. Jessie has  Issue is here https://github.com/NGEET/fates/issues/1478
   - 2deg land use files might be OK. 

- Spin-up strategy. 
   - People happy with this version. Will make CPLHIST next week. 
   - Nov for offline spinups AND
   - Testing all scenario machinery and spinup offline. 
      - constant harvest
      - accelerated spinup
      - transition to historical & future scenarios. Noone has the CMIP7 scenarios yet so we can use the CMIP6 ones.  
      - fix mass balance errors with land use
      - stomatal resistance error check issue. https://github.com/NGEET/fates/issues/1487

   - 1 Dec deadline.
      - CTSM5.4  - has ripple effect to require new cdeps etc. etc. 
      - Need all scenarios to be possible with the restart file that we create. 
      - There will be fire but not aerosol emissions. 

- AOB 
   - parameter file change. issue https://github.com/NGEET/fates/pull/1493
   - Betty & Terje visit. 
   - HPC meeting today. WRF input datasets. 

## Oct 17th 2025

-PRs
   - Matvey testing Jessie's initial density PR. 
   - need to make an issue about the lack of hydraulic failure in permafrost. 
-Issues
   - Harvest bug
      - Kjetil testing with a lower age threshold for harvest. Didn't fix the issue, just pushed it back later in the simulation. Progress ongoing.   https://github.com/NGEET/fates/issues/1478 
   - Stomatal Conductance issue: https://github.com/NGEET/fates/issues/1487 Rosie to investigate log files and make a branch if problem is persistant. 

- Tuning and diagnostics
   - LH bias in coupled simulations. 
   - Low VegC bias in offline.
   - CPLHIST diagnostics (compare CRUJRA and CPLHIST simulations)
  - Updated version of point script here: https://github.com/kjetilaas/Simple_Check_Spinup_Script/blob/main/Check_Fates_Points_NIRD_refactored.py
  - Example of output here: https://ns9560k.web.sigma2.no/datalake/diagnostics/noresm/kjetisaa/NorESM_Key_Simulations/n1850.ne16pg3_tn14.hybrid_fates-nocomp.noresm3_0_beta03a.2025-10-10/Point_Plots/
-AOB 
   - Carbon mass conservation (email from Gang Tang). 

## Oct 10th 2025
- New PR:
   - Update tuning /parameter files v26l (l=i+j)
   - fix FCO2
   - hydro mort update
- Coupled sim with 26ij
   - NorESM3b3a, with updated ctsm (see above)

- Diagnostics?
- Discuss proper setup for offline simulations (Jessie) with e.g. ensembles of points. 
   - Jessie will test 2d. Probably don't need sparce grid. 
- Harvest bug update. 
   - Update next week
- CPLHIST run diagnostics?
   - next week. It is running, but we haven't plotted up yet. 
- strategy for seed rain.
   - Long, entertaining story from Rosie. Seems to be more or less solved now. Although we have lost some desert grass in the process.  

## Sept 26th 2025
- Diagnostics
   - Follow-up workshop (Anna, Betty, Jeanne, Zosia?)
   - Minor issues

- Code
   - FCO2. Rosie to do ASAP and reach out to Jerry. CHECK UNITS OF FIRE AND GRAZING
https://github.com/NorESMhub/CTSM/blob/2a770b428c75de93c7d0270dc2a4c6fa29aaa73b/src/utils/clmfates_interfaceMod.F90#L2942
      - Make NBP variable. gC/m2/s 
   - Outstanding PRs on NorESM
   - Parameter update strategy.  Beta04 next answer changing update.  We can test new parameterization in coupled mode. 
   - Turning fire on. Matvey to add this to Kjetil's branch. Including for single point runs, but not in SP mode. 
   
-Tuning
   - Fire tests 26l 
   - VegC output 26l  
   - Kjetil's ongoing spinup. 26i 
   - Land use questions? 

## Sept 19 2025

Notes for diagnostics workshop
- Benchmarks to tweak 
   - Composite fluxes (NEE, NEP, Reco) 
   - Fire

- Nice-to-have capabilities. 
   - Maybe add capability to read and sum 4D variables along last dimension as a default behaviour? 
   - Arbitrary x/y 

Tuning 
   - 26h/i parameter file - include Adrianna's updates, altered btran implementation, tweaks on turnover. 
   - TRENDY 

Code 
   - Need to initialize soil carbon as non-zero.  Make and test a small/zero initi value with use_fates and N flags. 
   - FCO2 Rosie & Kjetil to work on this Frday pm. 
   - Hydraulic mortality PR. Will come in with new parameter file. 
   - New parameter file. 
   - ne16 spinup bug. CPLHIST bug. Jobs in queue. 

CTSM update:
  - CTSM5.4 comming soon: https://github.com/ESCOMP/CTSM/pull/3364
  - Differences to 5.3: Instantaneous vs averaged fields. (maybe states instantanenous and fluxes averaged?) 
  - BVOCs refactor?
  - Surface datasets... Mostly transient. 
  - Matvey will make a PR branch to test answer changes with CTSM5.4 
  - Transient urban in 5.4, doesn't work with FATES. 
  - Satellite phenology mode timeseries will change. 


## Sept 12 2025

- Check setup in coupled simulations. (Fire, LU, parameter etc)
  - Make default user_nl_clm 
  - plan simulation with all features on. Norman?
- Diagnostics
   - Fire PR? 
- PR from Kjetil.
- Spinup - longer spinup to equilibrate land ice and snow (perhaps not cause of salinity drift):
  - ne30 ready:   https://github.com/NorESMhub/NorESM3_land_only_dev_simulations/issues/65
  - ne16 crashes: https://github.com/NorESMhub/NorESM3_land_only_dev_simulations/issues/66
  - Land will run with ne30 forcing at ne16 but it is nonsense, probably to do with the nonsensical regridding in SE mode. 
  - Maybe put an issue on the CTSM repo (ESCOMP) to report this (Kjetil/Matvey?) 
  - Kjetil to make ne16 crashing situation into an actual issue. 

- Tuning
   Adrianna's new SP parameters. 

- TO DO (spinup)  
'Final((ish)' configuration:
medlyn
parameter file (26e)
16pft surface file
land use
fire (spitfire = 1)

   - Offline 1850 constant land use ne30 , fire, medlyn v26 parameters.  (Jessie) 
   - Offline historical ne30 
   - Coupled ne30 , fire, medlyn v26 parameters.  



## Sept 05 2025

Code.
   - FCO2 fix. 
   - 
Biases.
   - Coupled model tuning: look at coupled diagnostics, make spinup strategy
   - LH bias tuning update.
   - Rosie to integrate Adtianna's new SP parameters. 

Diaagnostics. 
  - Random seasonal plot field ordering. 

## August 28th 2025
last year's TRENDY
https://gws-access.jasmin.ac.uk/public/landsurf_rdg/pmcguire/ILAMB_output/GCP_280924aM2/

**Code**
   - Drought mortality PR - will pull this in with a new parameter file that modifies the HF threshold... 
   - AD spinup code change needed for NorESM FATES. Currently in CTSM. Kjetil to point Matvey to changes. 
   - Small patch related crash? Rosie to ask FATES team if it is OK to turn off check.
   - FCO2 issue : Rosie to add NBP as an output? 

**Biases**
   - Low NH LH bias: 
      - Rosie to look at turbulence parameters. 
      - Adrianna still investigating. 
      - Will put off doing a test coupled simulation until we have a better candidate parameter file. 
      - Do an SP run to see whether LH bias is derived from LAI bias or not. 
   - Albedo bias
      - Now appears to be low. 
      - Run CLM and FATES-SP to check these. 
      - Run albedo diagnostics on modified snow parameters (and check run). 
      - Rosie to ask Will about ADF albedo diagnostics. DONE

**Diagnositics**
   - Fire.  Unit issues. Looks generally too low. 

**TRENDY outputs**
   - FLUC flux. We don't have a Fire_closs_landuse term, which appears in Charlie's scripts. We think it is OK to not use this in the output for FLUC as we think that only harvest is driving LUC. Rosie to ask Charlie, Kjetil to submit irrespective. 

## August 22nd 
   - Albedo bias Decided it's within the tolerance.
   - NBP fluxes for TRENDY DONE 
   - Glacier vs FATES dynamic area allocation issue. Done?   
   - Rosie to make PR for the HF mortality.  [DONE] (https://github.com/NorESMhub/fates/pull/28)
   - LH bias (over land)
   - runoff (are "we" to blame?)
   - FCO2, how do we fix? 
   - other Trendy issues DONE

## August 15th 
* Debrief from NorESM meeting
   * Time limited for 1 deg
   * Spinup should begin end of August. 
   * Still some technical issues to resolve. 
   * Need 2 degree FATES land use drivers. 
   * Need CPLHIST offline spinup 

* Code/tag dev needs **in order of priority**.
Matvey:
   * Methane bug - Matvey looking at where the methane bug arises. Likely only happens with FATES on AND dynamic glaciers
   * Transition from 1850 to historical needs fixing. Transient lakes and urban (should ideally be on). Turned off because it needs interpinic. Is this possible and/or worthwhile? Matvey to determine what relative priority this has. 
   * Recent tags break our code for drydep, because of reading of SP drivers when NOCOMP is on. Flags need tidying up. 
   * MEGAN code refactor breaks FATES updates. 

Kjetil: 
   * Run coupled spinup with the land use on including AD spinup. 
   * Make PR for AD spinup changes. 
   * Make issues related to land spin-up
   * Eventually CPLHIST spinup but after some bias fixes. 

Marit:
   * Fix excessive logging of logging in the log file. 

Rosie: 
   * Check if there are necessary FATES updates. 

* . CTSM code updates. 
   * Reasons to **not** update before NorESM3 (code incompatibility): 
   * Recent tags break our code for drydep, because of reading of SP drivers when NOCOMP is on. Flags need tidying up. 
   * MEGAN code refactor breaks FATES updates. 
   * Reasons **to** update before NorESM3: 
   * Driver data for 5.4 - mostly historical drivers of land use and surface datasets. 

* TRENDY
   * Kjetil will be done with TRENDY probably by next Friday. Depending on the queue. 
   * Rosie to email Stephen. 

* Biases to resolve: 
   * Long-term boreal forest decline. 
   * C4 grass a bit low. 
   
* Diagnostics
   * Kjetil to make a point script to assess the long runs
   * Marit to add RMSE (WHICH HAS CAVEATS) to plots, and/or some other metric of skill? 

## June 27th

* NBP code tagged and ready to go, but atmosphere is receiving 0 value FCO2 flux (FCO2 on land side is non-zero, but SF_CO2_LND in the atmosphere is 0)(doesn't work at NCAR also, so probably we can leave this for now). It might be related to the change of coupler since CESM2/NorESM2. @monsieuralok might have look, but for now, we will merge it in as is and leave the passing of values for later

* Crash in IHIST case Nan values for pftareafrac. dumping site info. Can be circumvented by commenting out ENDRUN. This seems related to previous error of very small ffractional pftareas. We will just circumvent for now, but we should revisit this issue later.

* Which parameter set to use for b01 (and workflow to get his in)
Should we use 14 og 16 pfts? (Kjetil have produced 16pft param file, but currently it crashes when running it with ihist case). So probably we will run without the crops, but we still want an updated parameter file. Kjetil is working out which one from here (https://github.com/NorESMhub/noresm3_dev_simulations/discussions/168#discussioncomment-13584843), and we will try to make a final tag today.


- Next meeting? 
   - Add Charlie's parameter changes.  https://github.com/ckoven/fates/commit/6ab5305d1ebb10335564669cce1bf5a1d64ca1fb
 
## June 13th 2025
- status NBP flux PR 
  - ctsm: https://github.com/NorESMhub/CTSM/pull/140
  - fates: https://github.com/NorESMhub/fates/pull/20
  - implementation can be simplified. Rosie make a PR to ngeet/fates.

 
- updates from escomp and ngeet repos. CTSM5.4 and FATES api40(?) needs to come in in August. 
   - Are there other updates we need from this now? E.g. https://github.com/NGEET/fates/pull/1359
 
- Next few days:
   - Merge Mariana's pr's for ROF and CTSM
   - Update to ctms5.3.056 and fates to [sci.1.85.0_api.40.0.0](https://github.com/NGEET/fates/releases/tag/sci.1.85.0_api.40.0.0)
   - Pull or rebase #140 and #20 branches on noresm:HEAD
   - Make instructions for Jerry how to checkout NorESM with PR branches in the components.


- workflow after 15th (Mat on holidays)
- status crops
  - @kjetilaas check if luh files have to be updated for 16 PFTs, if so, update the scripts and files.
- test/spinups 
   - we now have cplhist output from noresm3a03c: https://github.com/NorESMhub/noresm3_dev_simulations/issues/143. Should we do a spinup with this? Or just a short test?
   - we have run into several crashes due to minor stuff (roundoff error and patch fusing) when testing 4x5 LU workflow. Do we need a full test with ne30 LU files?
   - 
   

## June 6th 2025
- NBP fluxes
- Land use. 
   - Kjetil will check with Charlie r.e. the step that are happening. 
- Crops.  #122 
   - Changes to the parameter file.
   - Rosie to find a parameter file that has crops and send to Matvey. 
- CTSM updates.
   - There are new CTSM tags. 
   - Changes to MEGAN factors. 
      - Changes to MEGAN include modification to the factors AND the potential for new compounds. 
      - Dirk and Øyvind need to know about these changes. This will come in with a beta tag. 
      - Matvey will tell them when the change comes in. 
   - NCAR will make some new parameterizations. We need to make sure that we don't change the size and shape of the restart file after the spinup starts. 
   - If the other model components will do their tuning in the presence of a CTSM with large biases, so we do not want that to happen. 
   
Priority List
1. NBP
2. Crops
3. Calibration & biases. Kjetil will create max diagnostics to check biases. 




## May 16th 2025
- NBP fluxes
https://github.com/NorESMhub/fates/compare/noresm...rosiealice:fates:nbp_outputs?expand=1

- 2 degree crash
https://github.com/NorESMhub/CTSM/issues/136

## May 9th 2025
Wins: 
- Kjetil ran FATES over Scandinavia at the results were pretty good...
- Jessie Needham will join us in September from LBNL. 
https://climatesciences.lbl.gov/profile/jfneedham/

- NorSink KO meeting yesterday. UiO will hire a PD to work on CLM-FATES across calibration & MIMICS. 
- We had a useful meeting on CLM6-FATES release priorities.

https://docs.google.com/document/d/1G_aNLoV3OTHVFIdKb6KUQDaJA8z3K3-wxzFaHISHBfg/edit?tab=t.0
\https://docs.google.com/spreadsheets/d/1aBk4Ye3DuPS8wtSCR9qLc9R9taCamXiWiuqkhw6-EeQ/edit?gid=0#gid=0


Agenda: 
- Photosynthesis/kb_leaf bug
- CO2/NBP links progress
- Dust
- AOB 


## April 25th 2025
Agenda: 
- Land CO2 to atmosphere
   - see Jerry's initial NorESM3-esm test. Rosie to focus on this:
   - Cherry picked charlie's commits from his branch on to this branch: https://github.com/rosiealice/fates/tree/nbp_outputs
   - Jerrys issue: https://github.com/NorESMhub/noresm3_dev_simulations/issues/115 
/nird/datalake/NS9560K/noresm3/cases/n1850esm.ne30_tn14.hybrid.3.0a01.20250410

   - Charlie's issue: https://github.com/NGEET/fates/issues/1320

- NHIST compset, Kjetil needs to create LU forcing files
   - NCAR have made LUH3 forcing files on glade. But don't know what they look like yet. 
   - We could do either:
      - 1. Full workflow with LUH2 & FATES & ne30. 
      - 2. Test LUH3 drivers in CLM6 (NCAR will do this) 
      - 3. Process LUH3 and run with FATES in regular grid
      - 4. Process LUH3 and run with FATES in ne30. (Kjetil will try and do this and go back to regular grid/LUH2/CLM-BGC if there are issues) 

- Diagnostics brainstorming

- FATES memory: adding FATES uses more memory, which accentuates the problems related to the memory leak. We should 1) check whether the reduced output affects this problem substntially. 2) Ask the FATES team whether memory can be reduced, esp in the restart files. 


## April 11th 2025
- CMORization : where does the regridding happen? Before output? After output? What are NCAR doing? 
- Go through project board https://github.com/orgs/NorESMhub/projects/5/views/1 
 (Matvey will migrate the project board to https://github.com/orgs/NorESMhub/projects/4 )


## April 11th 2025
- CMORization : where does the regridding happen? Before output? After output? What are NCAR doing? 
- Go through project board
https://github.com/orgs/NorESMhub/projects/5/views/1
- PRIORITIES FROM PROJECT BOARD
   - Crops v1. 
   - Calibration v2
      - Larches
      - C4 grass
      - Evergreen forest LAI 
   - Produce land use files @kjetil. 
   - CO2 coupling
   - Dust in alpha05 (May 9th) @Rosie 

- Add code update plans to future tags list? 
- Strategy for minor FATES changes (. Put in NorESM/FATES or NGEET/FATES? 
- Diagnostics priorities. 
   - Making benchmarks work with fixed bias plot axis limits 

## April 7th 2025
- Radiation issue. 
   - DATM doesn't work (radiation balance) with the same settings that are used in CAM
   - We need this to work to spin up with coupler history. 
   - Matvey, Bill S, Ryan and Keith are all working on this. 
- Memory Issue.
   - Maybe in OsloAero.  
   - Does coupled SP mode have a memory issue?
   - Try without high dimensional output?  Kjetil is testing.
   - FATES will increase in memory in NOCOMP until it is in cohort number equilibrium, in principle. 
- 2 degree model. 
   - Need to make 2 degree land use files (as well constant LU for 1 degree). 
   - FATES has its own land use files. Seperate from land-use timeseries. These are created direct from LUH2 and Peter's PFT maps. 
- Code upgrades that are needed from now on.
   - Coupled model has 3 max 4 tags from now on (i.e. 3 weeks apart).  
   - Reduction of complexity in LU drivers. 
   - Crops: what are the major errors we can fix on short timeline?
   - Nitrogen: decide for now to leave until NorESM3.5.
   - CTSM developments? Mostly not affecting FATES. Matvey will still try to pull from ESCOMP. 
   - FATES developments: drivers for SP mode. 
   - COMPSETS for CESM3 - maybe make these for NorESM3 after that.  
   - bug fixes before June. 
   - CTSM5.4 with CMIP7 datasets. ozone, Ndep, lightening? 

- Experiments with CO2 fertilization.
- Output of coupled simulation. 
   - Does the Amazon die? 
   - Need to look at seasonal cycle. 





## March 28th 2025
- WINS: FATES in CLM
- Drydep: need to put parameter file modifications in the new tag. 
- Spinup - need to run model with couple dmodel output for spinup.  
- https://github.com/NorESMhub/noresm3_dev_simulations/discussions/58
- Compset handling /parameter files
- Potential vegetation/luh2 spinups
 - https://github.com/NGEET/fates/discussions/1318
- Plan for fire emissions code
- Project boards/milestones cleanup
- Make a bias board 
- Diagnostics: 3D variables. Kjetil's script
- Planning for Geilo meeting. 

## March 14th 2025
- Hackathon on drydep PR
- Kjetil getting landuse spinup to work
- Rosie to sort out the land simulations page (link above)

## March 7th 2025
- Drydep PR
- Low output mode strategy - rosie to add list of fexcl variables to PR.
The new PR brings this into a usermods file which is applied in the case of low output. 
https://github.com/NorESMhub/NorESM/pull/654/files
- Brainstorming benchmarking (and triaging of other capabilities) in diagnostics. 
- Plan for when to work on fire emissions code

- Agenda for hackathon 
   - Dignostics issues (see below) 
   - Discuss this: https://github.com/ESCOMP/CTSM/discussions/2977#discussioncomment-12357559
   - And this: https://github.com/ESCOMP/CTSM/discussions/2206#discussioncomment-12355094
   - And this: https://github.com/NorESMhub/noresm3_dev_simulations/discussions/88

## Feb 27th 2025
- Say hi to Helene :) 
- Diagnostics issues and strategy. 
   - 4x5 resolutions. 
   - Colorbars for comparison plots
   - Higher dimensional output handling. 
   - Kjetils single point scripts. 
   - Introduction of basic benchmarks. 
       - Marit will work on all of this next week. Rosie and Kjetil will join on Tuesday. 
- CUPID and CMOR discussions with NCAR & NorESM - who to include? 
   - Rosie and Marit will join NorESM/NCAR meeting. Potentially together with Yanchun and/or Ada? 
- Drydep status. 
   - Matvey is testing this. Tests are failing that shouldn't. Rosie will check switches. 
- Planning for remaining necessary code updates 
   - Fire emissions 
      - might need another hackathon to finish. Currently need CTSM changes. Might have to be an internal CICERO (Rosie, Marit, Kjetil) thing to get this moving in parallel with the drydep work. 
   - NBP calcs.
      - Rosie will discuss this with FATES group on Monday. Clarify if this is downstream of bringing in fire emiss.  
- Photosynthesis update. How to bring in?
   - We will not bring this in now, but work with the old code (Ball-Berry based) for now, and do the hand tuning with that for now (see next point).
- NOCOMP hand tuning status.
   - Rosie working on this. Will not spend too much time on this now, but we need a parameter set that does not have major (continental scale) biases, when we start using NOCOMP in NorESM3 testing.  
- Land use spinup status? 
   - No updates

## Feb 14th 2025
- look through project board
- visit from jeanne. 


## Feb 6th 2025
- Look through 'in progress' and 'to do' tasks on https://github.com/orgs/NorESMhub/projects/5
- DUST. Do we have an issue or discussion for this? 

## Jan 29th 2025 
- Drydep PR update 
   - Rosie to change parameter file, with changes to z0mr and BET fluxes,  make new file, put in right place, give the right name and then change in the defaults to point to this file. 

- Continuation of ILAMB saga
- NOCOMP Spinup and equilibration tool. 
   - Kjetil has run 100 years AD, branched post-AD from year 60 
Here are the post-AD diagnostics. 
https://ns9560k.web.sigma2.no/datalake/diagnostics/noresm/kjetisaa/n1850.FATES-NOCOMP-postAD.ne30pg3_tn14.alpha08d.20250129_fixFincl1/clim_maps/

Comparison with the online simulation shows that some parts of the Amazon are dead in NOCOMP mode which are not in SP mode: 
https://ns9560k.web.sigma2.no/datalake/diagnostics/noresm/kjetisaa/n1850.ne30_tn14.hybrid_fatessp.20241219/clim_maps/ANN/n1850.ne30_tn14.hybrid_fatessp.20241219_ANN_TLAI_0053-0063.png



- Strategy to move to the new photosynthesis code.


## Jan 23rd 2025
- ILAMB: rosie to email ILAMB people. 
- Drydep PR. 
- Dust issue. Might be:
   - drydep related rather than all emissions-driven. Plot out the difference in drydep of dust. 
   - difference in emissions need investigation. Might be due to the soil moisture. 
   - zetamax
   - remove create_crop_landunit from CLM-SP  run?
   - maybe start the CLM-SP run from coldstart? 
   - use_bedrock = .false.
   - biomass heat storage. 
   - zender vs leung. 

- Friday timeslot conflicts.
  - move next meeting to thursday. 
- Plan for CLM-Norway meeting 
   - Rosie to do some slides on projects. 
   - Rosie to put Jeanne in touch with Alok. 
- NOCOMP spinup planning
   - Run each new land tag (roughly) 
   - Kjetil to get in touch with Charlie. 
- Diagnostics axes limits. 

## Dec 20th 2024
- SP mode & Adrianna's calibration & Ryan's branch. 
- NOCOMP spinup 
- Diagnostics - any outstanding issues? 
- MEGAN update? 


## Dec 13th 2024
Diagnostics questions - also to be addressed later. 
MEGAN status. 
Plan for new coupled simulations - ideally to have dry dep and megan in alpha 09. 
Plan for new offline simulations  - Rosie to make all the aspirational simulations into issues. 

## Dec 6th 2024
WINS

https://github.com/NGEET/fates/issues/1295
Greg has madeand issue and wil work on a PR that moves the FATES parameters that are switches into the namelist variables. 

Marit's diagnostics package can now be seen on the internet!
https://ns9560k.web.sigma2.no/datalake/diagnostics/noresm/masan/

Lasse Keetze is starting his postdoc with Norbert and Kris and is keen to continue CLM-FATES calibration and to join our meetings at least some of the time.  

AGENDA
- Getting to the bottom of the Ci passing confusion. 
  - If possible, update to alpha08e, and kick off a test sim. 
- Q&A on diagnostics incl. 
   - How to move data onto NIRD and figures on to the visible datalake.  
      - Documentation: https://noresm-docs.readthedocs.io/en/noresm2/output/archive_output.html 
      - Also, see the issues on noresm_dev_simulations, where you can see where raw data is stored, e.g. https://github.com/NorESMhub/noresm3_dev_simulations/issues/65  

   - How to ge the 'compare' option to work. (I tried it and it said my argument was invalid) 
   - Timestamp stuff will affect upcoming tags. 
   - Should we 
      - Integrate this into the NorESM workflow
      - Put in NorESM repo? 
   - Benchmarking - look at the NCL package and decide which of them to keep. 
   - Ada's meeting on broader strategy next Friday (13th) 2pm.  
   - 


- Status on drydep
- If time: clean up project boards

TO DO FROM LAST MEETING

Matvey to make changes to the way leaf C_i (internal co2 concentration in the mesophyll) is moved between FATES and CTSM. DONE, PR in progress. 

AFTER THAT Submit PR on MEGAN back to main CTSM and FATES repos. NOT DONE YET

- 78 PFT surface dataset changes to parameter file.   ToDo 
Make xmlchange scripts to patch onto changing FATES defaults. ToDo 


## Nov 29nd 2024

WINS
- INES2 budget news
- MEGAN running and sending non-absurd isoprene to NorESM (which sends back v odd climate but...) 

AGENDA
- Issue with git clone. Is v slow. Maybe to do with 12k references? Or stale branches?
- Matvey trying to get rid of python dependencies in testing routines, which means that we would not do FATES tests of things that are turined on by the parameter file? FATES needs NumPy and SciPy. 
The parameter file in FATES is gneerated by a python script. 
- Plan for PR acceptance and modifications. (if Matvey & Mariana are both here)
   - HYPOTHETICAL CASE
   - Rosie makes PR and runs test suite.

   - Matvey has changes to make to make code nicer from code review - does he:
   - a) add changes to existing PR and go back through testing cycle or 
   - b) make a new subsequent PR? 

   - Matvey has changes to make to make THAT ARE CRITICAL 
   - a) add changes to existing PR and go back through testing cycle or 
 
- Think about how to run Marit's diagnostics on megan and dry dep testig runs. 
- Update on dry deposition code status. 
   - Need to think about benchmarks (maybe in OsloAero if it behaves itself.) 
- 78 PFT surface dataset changes to parameter file.  How to handle NorESM default parameter file? (i.e. for drydep, megan, twostream, crops, calibration).  Make xmlchange scripts to patch onto changing FATES defaults? 

TO DO FROM LAST MEETING
- rosie to make a new param file with MEGAN changes AND twostream model. And add to the notes for the new run. DONE

- Matvey to make changes to the way leaf C_i (internal co2 concentration in the mesophyll)  is moved between FATES and CTSM.  NOT DONE YET. 
- AFTER THAT Submit PR on MEGAN back to main CTSM and FATES repos. NOT DONE YET

MEGAN global totals. 
![image](https://github.com/user-attachments/assets/feadb952-007d-4b0f-9560-d5b7d01d5019)
DRYDEP
![image](https://github.com/user-attachments/assets/0983ead6-c0ac-4080-9f67-f70e5c81e9bc)



## Nov 22nd 2024

- News: Durin postdoc interviews. FATES upcoming projects board. 
https://github.com/orgs/NGEET/projects/15/views/1 
- Standaline CTSM has externals consistant with alpha08. For standalone testing. 

- upcoming run. 

- MEGAN PR status. 

https://github.com/NorESMhub/noresm3_dev_simulations/issues/61
<fates_paramfile>lnd/clm2/paramdata/fates_params_api.36.1.0_14pft_c241003_megan.nc</fates_paramfile>
- Diagnostics 
    -  Marit's DP
https://github.com/maritsandstad/xesmf_clm_fates_diagnostic

    - How to run NorESM diagnostics?
    - Add diagnostics for MEGAN to NCL package? 
- 

## Nov 15th 2024
- Status of MEGAN testing
   - Mariana have done quite a bit of testing. Conclusion: NorESM2.5_alpha08 will need to have Rosie's PR on MEGAN. 
   - TODO: Mariana has made a PR to Rosie's branch. Will need to be accepted (by Rosie). Mariana will then be merged into NorESMhub. 
- Heiko's request for CLM fields (available with FATES?)
   - https://github.com/NorESMhub/noresm3_dev_simulations/discussions/50 
   - Rosie will have to look into this. (We will not provide all of these now, but that is probably fine.) 
- Discuss any issues with testing protocol 
   - MEGAN PR also includes the new test suite. 24 test. 20 are currently passing, two don't pass because of we don't have numpy, needed for fixedBiogeography. Not sure about the last two. But take home is that this is quite good (we test much more now than earlier). We run with updated CIME (in NorESM2.5). Mariana have changed the tests that used months to use days.    
- Albedo issue solved in tuning task force.
   - Win!!! 
- little bit of work in drydep PR still tbd. 
   - Season indexing needs to be finished. Should be ready by next Friday. (This will go into alpha09).
- Status of marit’s disgnostics. If/how to integrate into the NorESM workflow. 
   - We will come back to this next week when Marit is available. 
- CMIP7 data request, which variables can we provide.
   - https://github.com/NorESMhub/noresm3_dev_simulations/discussions/53 
   - Kjetil will follow up, together with Rosie. 
- CMIP6+ forcing data are available (I think). Should we test these.
   - https://github.com/NorESMhub/noresm3_dev_simulations/discussions/49  
   - Kjetil will follow up, together with Rosie. 



## Nov 1st 2024

-  First meeting of tuning task force. 
https://github.com/NorESMhub/CTSM/wiki/Useful-NorESM-github-links

-  Stuff to work on in hackathon
- Rosie : Report on status of MEGAN and drydep PRs.  DONE
- ALL : Discussion of diagnostic strategy. 
- ALL : Discussion of how to document offline simulations DONE
- ALL : Figure out how to run diagnostics package(s) (to socialize this skillset). 

Here is a possible suggestion for division of labour in things that need to go into alpha09.
- @marit : diagnostics. Add MEGAN and DRYDEP fields. 
- @matvey : testing or PRs. 
variables, setup, analysis, etc. 
- @kjetil : code review? 
- @rosie : query dry deposition differences (why are they almost 0? maybe cpl.hist velocity is right variable). Document the SP cases. Alter the parameter file to include crop PFT area in hlm_pft_map.  Sort out 2FA!
- @mariana : Finidat issues. 
Make issues to create coupled simulations with drydrp and megan branches (and CLM-SP for comparison)? 
Testlist & testmods. 
- @alok : Run test coupled simulations with drydrp and megan branches? 
- @ane : learn how to do testing from mariana. 

## Oct 25th 2024

* alpha tag/betzy updates. 07 is done. 08 is in progress. 09 is FATES updates.
   * We will have a full-day hackaton Nov 1. 
* CTSM FATES board (this is a thing, that will be discussed at the SE meeting). https://github.com/orgs/ESCOMP/projects/10/views/1
    * Rosie will try to join escomp/ctsm SE meeting in two weeks.
* Diagnostics
    * Land diagnostics [plots](https://github.com/NorESMhub/noresm3_dev_simulations/discussions/48) look weird.
* Megan outputs. 
* Megan and Fire updates after alpha08.



## Oct 18th 2024
* Discuss alpha tags plan. 
* Question about accounts for debugging NorESM runs and Betzy queues. 
* Megan PR
* Drydep PR
* Land diagnostics? 

Notes on testlist commands. 
./query_testlists --list categories 

The simulations go here
https://github.com/NorESMhub/noresm3_dev_simulations

The discussion of tags is here:
https://github.com/NorESMhub/NorESM/discussions/575


## Oct 11th 2024
* ACTIONS.
    *  Make noresm branch of FATES. done
    *  Rosie: make changes to config to allow runs to crash on Betzy. 
    *  Rosie: Add changes to externals.cfg to point to rosie's drydep branch. done
    *  Rosie: Make the drydep code work! done
    *  Rosie: read system testing in noresm documentatation 

* Update on dry deposition PR status/testing.
* Strategy for PR for FATES-side changes. 
* Strategy for debug-testing? Do we need a less expensive case? 

## Oct 4th 2024
* CTSM modules - matvey has a branch, update_login3. Needs to be turned on and turned off... (only login3 is working on Betzy right now). 
* **Improved formatting of notes :)** 
* **Update on simulations**: Status of new surface dataset testing. FWIW the calibrated parameter file to use for additional simulations is [here](https://github.com/rosiealice/fates-global-cal/blob/main/rosie_ppe/gaussian_emulator/parameter_outputs/manual_nocomp_calibration__16july.nc). Alpha06 tag. Points to new surface dataset without the SE grid error.
*. Where to put the CLM53-BGC initial condition data? In a 'do not use' folder in main inputdata directory? 
* **Drydep and megan PRs**: Testing of drydep code. If and how to submit to CTSM/NGEE repos. Mariana will send instructions on how to run coupled mode. Rosie will try and run. Copy branch and merge the main repo into it should fix this...  
* **Mats' issue** with runoff discussion. Mariana's idea to run CLM-BGC and FATES-SP to compare runoff into labrador sea.  Maybe invite Mats and Ada to discuss tuning strategy for this.  
* **FATES SPITFIRE OAAT ensemble**: Ran over the weekend. Need to analyse. 
* **16pft surface dataset**: still need this for the SE grids AFAIK. There is an issue to make 4x5 degree dataset, and so we should also ask them to make an ne30pg3 grid https://github.com/ESCOMP/CTSM/issues/2810

## Sept 27th 2024 
* Wins: lots of projects funded, including NorESM4CMIP7 and INES2. 
* drydep code
    * Rosie made a PR: https://github.com/NorESMhub/CTSM/pull/87 ¨
    * Does run in offline (NOCOMP) mode. Needs to be tested in coupled NorESM mode. Mariana will test. 
* New fire parameters in the making based on a fire PPE (Rosie)
* Matvey testing and making NorESM working on Betzy after updates on nodes. 
* CTSM5.3 brought in (including new surface datasets and dust parameterization). Required updates to CIME ++. Should be ready by next Thursday (when new simulations will be started). 
    * Marit will run CTSM5.3-FATES-SP spin-up with default setup. Needed before next Thursday (Oct 3.). 
    * Rosie will update FATES parameter file. Potentially rerun spin-up again with this if time (good to do, but not critical)
    * Mariana will verify functionality in coupled NorESM2.5. 

## Sept 20th 2024 
* Think about what happens in FATES with 78pft surface dataset. 
* Thinking about FATES-SP runs. Ok?
* Status of drydep issue
    * Rosie have made a draft version. Need to look up Wesely 1989 to understand how the season indexes should work, to correctly calculate this in Fates.
* Regridding and plotting
    * See: https://github.com/NorESMhub/noresm_simulations/discussions/40#discussioncomment-10695049
* Mariana have written info on: :
    * MEGAN: https://github.com/NorESMhub/CTSM/discussions/86
    * drv_fields_in: https://github.com/NorESMhub/CTSM/discussions/85 
* Timeline (hopefully):
    * New CTSM5.2 SE dataset (with corrected soil properties) available:
    * CTSM5.3 hopefully ready around end of next week
    * For now, we could do a short spin-up with fixed 5.2 surface data, to run coupled NorESM. (CAM-Nor people might want to look at this).
    * We probably need a couple of weeks before we can do i) CTSM5.3 simulations and ii) NorESM-FATES-Nocomp simulations. (Need to keep in mind that NorESM-FATES-SP probably also have problems with drydep)

## Sept 13th 2024 
* System updates
    * Matvey will test new modules on betzy on Monday. 
* Dust
    * New initial condition files (for CLM53) and surface datasets being made at NCAR with the new non broken surface datasets. 
* Spinup: 
    * Alok made a FATES-SP run which ran at https://github.com/NorESMhub/noresm_simulations/issues/37
    * We could run a FATES-SP run with the new surface datasets to see the impact of dust... 
* NorESM meetings will shift to being development meetings. 
* Fire code: need to write last part of fire emissions code. Maybe not required to make FATES NOCOMP work in coupled mode. 
* MEGAN
    * https://github.com/NorESMhub/fates/pull/8
    * FATES-SP mode produces VOC values presumably using ghost pft indices. 
    * It is plausble that FATES NOCOMP mode will do the same thing, and produce the same erroneouosly mapped VOC emissions, in the absence of getting the MEGAN FATES code working. 
* Dry deposition
    * Drydep scheme needs 1) wesley vegetation type and 2) season index. 
    * 1) Wesley vegetation type can be created by FATES 
    * 2) Season is a strange beast. Need to look at the original paper to figure out how to calculate it. Potentially send the season index from FATES

## Sept 6th 2024
* Action items and updates from NorESm2.5 meeting
    * NorESM2.5 code 'chill' at the end of the year. 
    *  means we need to prioritize outstanding chemistry coupling issues and nitrogen coupling. 
    * There will be a spinup and calibration 'task team' lead by Jerry. Need to think about the 'equilibrium' state of FATES wrt LULUC. 
* Next step is to run a simulation which has FATES-SP and compare with the CLM51-SP simulations. 
    * **Alok** will run this and **Mariana** will write an issue with instructions in it.  
    * This will be 'out of the box' FATES per the latest NorESM-CTSM tag 
    * AFTER that, **Rosie** to point to new FATES parameter file, assuming that nothing goes wrong. 
    * AFTER that, we will check that we have all the most up to date snow schemes etc. 
 
* Discussion of dry deposition issue. 
    * Next friday 13th we will do 9.30-11.30ish mini hackathon on this. 

* Status of fire and VOC PRs. 
* Dust emissions and surface file in SE vs FV
    * **Marit** to make issue on ESCOMP about the strange PCT_CLAY strangeness. 

## Aug 16th 2024 
* Status of code after Betzy module debacle. 
* Status of FATES calibration and spin-up. 
* Recap of discussion of diagnostics package. 
* FATES Initial condition interpolation for SE grid 

## Aug 9th 2024 
* Discussion of options for the diagnostics package. 
https://docs.google.com/document/d/1oHEAzWj4yBi2n5DJLXjw180K_cGixBnaTRBcB5zuIpY/edit

## June 28th 2024 
* Allocation - current and requested. 
* Workflow on Sigma2 
* Calibration status. 
* trigrid status: is working promisingly, with the possible exception of dust: 
https://ns2345k.web.sigma2.no/datalake/oyvinds/diag_run/test_nf1850oslo_trigrid/CAM_DIAG/
and
https://ns2345k.web.sigma2.no/datalake/oyvinds/diag_run/test_nf1850oslo/



## June 21st 2024 

* Updates
    * Calibration
    * Trigrid update
    * Ada discussion r.e. august runs
Configuration notes:
noresm2_5_alpha03_v1 in my fork
git clone  https://github.com/mvertens/NorESM.git
cd NorESM
git checkout feature/noresm2_5_alpha03_v1

TRIGRID case: 
./create_newcase --case /cluster/home/mvertens/noresm/test_nf1850oslo_trigrid --compset NF1850oslo --res a%ne30np4.pg3
_l%0.9x1.25_oi%ne30np4.pg3_r%r05_w%null_z%null_g%null_m%tnx1v4 --project nn9039k --run-unsupported

SE grid case: 
./create_newcase --case /cluster/home/mvertens/noresm/test_nf1850oslo_trigrid --compset NF1850oslo --res a%ne30np4.pg3
_l%ne30np4.pg3_oi%ne30np4.pg3_r%r05_w%null_z%null_g%null_m%tnx1v4 --project nn9039k --run-unsupported

Status of the FATES code on the CTSM repo? 

* Discussion of Betty's PhD project. 


## May 31st 2024
 Agenda
* Updates
    * CICERO 'NextGenCarbon' project funded :) 
    * calibration
    * trigrid
    * land use discussion
    * N cycle plans
* Compsets discussion
* Need to crate a protocol for NorESM3 coupled spinup. Perhaps in September.  Both for :
    * the standard coupled model spinup
    * Emission-driven spinup
    * FATES spinup (with land use change) 


## May 24th 2024

Agenda

- Fire and BVOC code (Matvey doing coldstart temperature initialization for CTSM. Needed to make excess ice the default option.) 
- Calibration updates  
-  
- BECCS v0 implementatioh. Does not pass balance check yet.  https://github.com/rosiealice/ctsm/tree/BECCS_v0
- Meeting with Charlie (and Ryan) on Wed at 5pm CET to talk about land-use spinup (& nutrients). 
-- Mariana, Ada and Mats gave talk to the CESM co-chairs meeting on Tuesday on NorESM plans.
- Tri-grid and diagnostics. 
-- Mariana and Bill have done loads of work dealing with the complexities of the mapping, building on some previous work in E3SM. 

## May 3rd 2024
Agenda
- Discussion/continuation of fire emissions. Who will do the last bit of code. 
- MEGAN/BVOCs.
- Calibration update https://docs.google.com/presentation/d/13MZ4SKOA_viBf86DLF7h1VCLZcmrUyGOhtgPoI431XM/edit?usp=sharing
- Diagnostics brief update.  

Action: 
- Explore trigrid in CMEPS. Make sure it works
- Test trigrid:
  - F compset, 2deg atm, 1deg land. Both FV
  - F compset, 1deg atm, 1deg land. Atm SE, land FV
  - F compset, 1deg atm, 1deg land. Both SE
  - B compset, 1deg atm, 1deg. SE/FV (atm/land). Check conservation


## April 26th 2024
Agenda

- Model calibration update
- Discussion of ensemble diagnostics conversation with NCAR. 
- Update on to do list for NorESM. 

Action- Rosie to arrange discussion on SE diagnostics package with Will, Daneiele, Mariana...

## April 12th 2024
- Matvey working on the ex cess ice in CTSM. The new lower (frozen) initial soil temperature breaks a FATES-hydro test which was previously passing but liekly would have failed in a longer test and exposes the inability of FATES-HYDRO to deal with totaly frozen soils, which we should probably fix independently. We can discuss this in the FATES SE meeting on Monday.  

- Report from the CMCC-NorESM meeting and follow-up items. (we didnt talk about this but the meeting was great and CMCC are still using CLM4.5/5 and so there are not any real imminent land related collaboration).  There was discussion of how to have common github repos (ongoing), and how to do CMIP7 spinup, and how to do SE diagnostics. 

- Status of **fire emissions** coupling. Made PRs to both NorESM/ctsm and NorESM/fates branches. Still missing the part to deal with the emission species. Matvey will work on this potentially next week. 

- Status of **MEGAN coupling**, per https://github.com/NorESMhub/CTSM/issues/36 
- For the PRs to the FATES and CTSM main repositories, we should 1) wait for PRs to be accepted into the main FATES forks. 2) rebase onto the main FATES/CTSM repos. 3) Make new PR from branch into those repos. 

- **CH4** NorESM doesn't have emission driven methane. But the reasons why seem to be that CH4 does not come out of the land, despite being calculated there.   Mariana does not think that moving CH4 fluxes to the atmosphere might not be too difficult.  Dirk might be doing interactive CH4 in NorESM as part of CN-coESM project. There are no hooks in mediator to accept it from the land, and no hooks in CAM to do with it so that would need fixing. In CLM5.2, wetland extent is going to be lower (from Will). Action is to email Dirk (Rosie). Zosia (CICERO) is potentially interested medium-term in using a fully coupled emissions-driven methane model and greater emission driven capacity is desirable. A coupled of people on the CLM side are also potentially interested in this. 

- Discussion of manage_externals change to git submodule.  Possibly Matvey and/or Mariana to push back to NCAR on the need for community engagement on change tp basic workflow and dependency on external organizations system python settings. 

## March 14th 2024
Meetings in March 2024, including 2 day hackathon,  were dedicated to fire emissions coding.
[Project board link](https://github.com/orgs/NorESMhub/projects/6)

## Feb 7th 2024

 - NorESM2.5 vs NorESM3: Fire emissions, bvoc's, nitrogen in FATES. Hackathon for fixing these issues before September?
   - [Fire emissions](https://github.com/NorESMhub/CTSM/issues/35) plumbing next week (every two weeks friday 9:30-11:30)?
   - NorESMhub/fates branch and NorESMhub/CTSM branch for fire emissions development. Give Rossie/Kjetil rights to these.
 - NorESMhub/CTSM tag with FATES-two-stream parameter file: feature/two-stream. [rosie's branch with two-stream on](https://github.com/rosiealice/fates/tree/twostream_parameter_change)
 - INES interim meeting in September. 
 - Frost mortality: low prior, no plant hydro for now.

## Feb 2nd 2024

- FATES and Nutrients moved to norESM3?
- Outcome of frost mortality discussion. 
- Update on coupled FATES-SP testing strategy. 
- Update on Adrianna's parameters. 

## Jan 26th 2024
Suggested compsets and parameter files for coupled simulations (to be filled in, pointing to separate tags in NorESMhub/FATES):
- FATES-SP twostream with default parameters.

- FATES-SP new configuration/parameters (Rosie and Adrianna)
- FATES-NOCOMP existing parameterization from Jessie (with or without the modifications to leaf layers). Needs to be spun up (1850, transient etc.)
- FATES-NOCOMP/CN.
- FATES-NOCOMP/CN with land use.
- FATES with nutrient coupling goals for NGEE/FATES and NorESM (timeline, demand ...)

## Jan 25th 2024
- Defining configuration for the first tests of NorESM2.5. Waiting for some OsloAERO tunings from NCAR. Mariana has some issues with restarts in 1850. 
- We need to define a configuration in FATES for testing. 

Hierarchy of FATES complexity runs. 
1. FATES-SP twostream with default parameters. 
    The twstream model is turned on in the parameter file by changing the _fates_rad_model_ variable to "2"
2. FATES-SP new configuration/parameters (Rosie and Adrianna)
3. FATES-NOCOMP existing parameterization from Jessie (with or without the modifications to leaf layers). Needs to be spun up (1850, transient etc.) 
4. FATES-NOCOMP/CN. CAN WE MAKE THIS PART OF NORESM3? 
5. FATES-NOCOMP/CN with land use. 

Summary of Spectral Element diagnostics
- SE runs do not work in the normal diagnostics package. 
- xESMF can be used in python to plot data, but isn`t part of a running diagnostics package yet. 
- Tri-grid capacity can in principle run atmosphere on SE and land on FV but this is scientifically wierd. 
- Keith O is using an old NCL diagnostics package with FV coupled versions to debug the CLM5.1 coupled issues (effort is mostly around snow and albedo and shrubs). 
- The existing diagnostics package is actually a bit hard to integrate into an efficient workflow as it needs to be moved outside the HPC firewall to view the results and that can be clunky. 
- Adrianna Foster (NCAR) and Jessie Needham (LBL) have been running ILAMB on ensembles of FATES. This does not as far as I know run with SE grids, but is useful in terms of hitting the available benchmark data. 
- Best approach might be to 1) operationalize the ILAMB approach and 2) test whether it can run with SE output and 3) discuss SE diagnostics with NCAR and 4) create nimble skeleton plotting tool for FATES output to assess the realistic workflow requirements. 


## Jan 19th 2024

 - NorESM AMIP run with SE NorESM
 - Same but with FATES
 - Diagnostics for SE. CAM diagnostic package with xESMF by Jessie (but it's slow). 
   - Use Keith NCL scripts
   - Output at 1 degree at run-time
      - Loose relationships within a gridcell for land variables
   - Run on different grids for the atmosphere and land.
      - More runtime
      - Changing coupling variables when regriding. ATMxLND will not be as straightforward as in 1to1
   - Make a package out of CAM package for CLM. 

## Jan 12th 2024. 
As soon as two stream tag is in at ESCOMP.
 - Mariana will do 2deg 10-20-year FateNoComp and BgcCrop degree runs with NorESM2.5-dev - CAM on the finite volume grid on the piControl. 
 - First, offline spinup with CPL history from CMIP6. 2deg FV resolution. Use DATM forcing from CMIP6 and run 100 years forcing CLM/FATES nocomp with the DATM forcing. Will see how well the plants are evolving. Need to ask Dirk for location of forcing files for piControl.
 - Rosie will provide the parameter file tag. Make a tag on NorESM-tage for checking out the new parameter file.
 - Make a CTSM tag that corresponding to the two-stream tag at ESCOMP. 
 - Make another tag of the one above which points to fates tag Rosie will provide.
 - Make a NorESM tag to point to CTSM tag above.

## Jan 4th 2024 
Issues to make FATES operational for NorESM2.5

- Init_interp issues. Will NorESM spin-up different resolutions independantly? 
- Ways to visualize spectral element (ask Keith). 
- CMORization for FATES variables. 
- 
- 

[FATES gantt chart](https://docs.google.com/presentation/d/18zroN_251jpzrxZ12PM8Vx54eS4A4KBEdnS5qwtXJKY/edit#slide=id.g29c54678d5b_0_0)

Project board for NorESM-FATES lives on the NorESM repo [here](https://github.com/orgs/NorESMhub/projects/5/views/1)

## Nov 24th 2023. 
CLM-FATES is three times slower than CLM51 after 35 years. 
Mariana to make the FBG true for the timing test. This should improve timing.
We discusses the sunderlying setup for NOCOMP mode in light of the potential to improve the speed with fewer cohorts etc.
[link to charlie's slide deck here](https://docs.google.com/presentation/d/1R9bTNjlN6jiFLHD4dR8uFW6dGPp3Y0z0vDyXXTB9G48/edit#slide=id.p)
<img width="308" alt="image" src="https://github.com/NorESMhub/CTSM/assets/12954691/f7f043ee-8c1a-442d-a6c3-1a8988b04c11">

## Nov 17th 2023

1. Issue in `call t_start()`  in CNDriver
2. Compset for use_fates_nocomp
3. Output for performance testing: 
   - Runs with standard output + PFS tests
   - [Fates hist PR](https://github.com/NGEET/fates/pull/1119)
   - Output for spinup: FATES_VEGC, LAI +??? 
4. [CTSM5.2 project](https://github.com/ESCOMP/CTSM/projects/36) [CTSM5.2 branch](https://github.com/ESCOMP/CTSM/tree/ctsm5.2.mksurfdata)
5. Timeline for CTSM6.0 and CESM3: 
   - Preliminary: Winter 2024: includes CTSM5.2, Matrix CN, Dust emissions, Tillage ...
   - Code freeze: Summer 2024
   - Tunning: Winter - pre-tunning, Summer: actual tunning.
6. ILAMB and diagnostics, PPE diagnostics. NorESM tunning: which diagnostic package to use? 
7. [Landuse and preproc tools for mksruf_*](https://github.com/ESCOMP/CTSM/discussions/2206)

## Nov 10th 2023
1. Performance Test for FATES. Use the current out of the box. Need to define the compset, tag resolution etc. Will wait for the restart bug to come into CTSM. Issue [here](https://github.com/NorESMhub/CTSM/issues/29) 
2. INES2 - need to clearly state what will happen without more funding. 
3. Need to decide whether FATES tags live inside the NorESM repo or the NGEET repo. 

## Nov 3rd 2023. 
1. Issue with input data disk space. Do we want to be testing etc on Fram as well as Betsy? 
Fram mostly used for offline land configurations. Do we need coupled model to be tested there? 
Mat and Mariana to discuss Betsy vs Fram usage. UiO people mostly using Betsy with release tags. Other developers using Fram. 
NorESM-3alpha is current development branch. 

2. Discussion with Betty on MIMICS+
3. Next steps with FATES once restart bug is fixed. 
- Wait until the radiation scheme and the bugfix for FATES restart are available to do performance tests. Do these with NOCOMP at nominal 1 degree resolution (also FV 2 degree). FATES performance should spin up in 20 years - also verify this.
  
- Spin-up script sorted for FATES. Issue added to [project board](https://github.com/orgs/NorESMhub/projects/5/views/1)

- Need for N cycle to be linked from FATES to CTSM. Plan to do the CTSM side changes on the NorESM branch, .

## Oct 27th 2023

1. Discussion of Fram CESM compilation issues. Discussion [here](https://github.com/NorESMhub/CTSM/discussions/37)
2. Restart bug for FATES.
3. NES2 proposal  


## Sept 29nd 2023

Discussion of FRAM: 
1. Discussion with Greg and Ryan on FATES NOCOMP bug will happen on friday at 5pm 
2. INES2 land model work package in preparation. Rosie & Heiko leading WP2. Please get in touch if you want to discuss anything. 
3. Adele Zaini will start PhD on Oct 16th working on BVOCs in NorESM/CTSM/FATES
4. Interesting discussion of modularity on [ILMF forum](https://hydro-jules.org/international-land-modeling-forum-ilmf). Model parameterization forum on Oct 10th. 
5. New progress on calibration of tree allometry and respiration in FATES (Jessie Needham and Adrianna Foster). Much healthier boreal forest! (was a big bias in last weeks calibration). 
6. Need to decide on he CTSM version for NorESM2.1. The current tag is v5.0.14 

## Sept 22nd 2023

1. We have created [this board](https://github.com/orgs/NorESMhub/projects/5) to track issues with FATES that need to be completed for the sake of the coupled NorESM FATES_NOCOMP 

2. @rosiealice gave a talk on the latest calibration efforts which are looking good. [here](https://docs.google.com/presentation/d/1LajDaZ5-OuLvU0EkkytmgGbNFQcqdtVi55NaLv3Njp8/edit)

3. We will have a meeting about the NOCOMP restart bug next week. Greg will organise the time.

4. New updated issue on fire emissions logic:  https://github.com/NGEET/fates/issues/1088 

5. We had a CLM meeting on the[ESCOMP CTSM-FATES tasks board](https://github.com/orgs/ESCOMP/projects/10) , which are heavily parallel with our board. The notes should be [in the minutes]( https://github.com/ESCOMP/CTSM/wiki/Meeting-Notes-2023-Science) (but are not yet.. 

6. INES2 planning underway. WP2 (land) and WP4(coupling) most relevant here. 


Actions: 
- Rosie to send Mariana restart dataset . Mariana will run a restart test. 
- Add issue to the board to cover nutrient calibration 