This page outlines all the steps necessary to initialize a real-time FMRI session AT THE SCANNER. This is not the pre-scanner checklist. 

** Prior to heading down to the scanner (ideally several days in advance), ensure pre-scanner checklist is done. **

## Gather Equipment and Initialize Computer and Matlab
1. Necessary equipment: realtime GKA37 MacBookPro + bag + charger + crossover Ethernet cable + ethernet-to-USB-C adapter. 
2. Log in as nfuser. (Ask GKA for password). 
3. Plug crossover ethernet cable into any available ethernet port on the ethernet switch. (The switch is located behind the computer monitor that is on your left as you face the scanner. The switch itself is mounted on the underside of the shelf at about eye level). 
4. Boot Matlab. `tbUseProject('neurofeedback');`
5. Verify that the scanner computer is mounted (check the neurofeedbackLocalHook for the mount point, but default is `/tmp/realTime/RTexport_Current/`
6. Verify that the parallel pool has started and is running. (`gcp` should have output - Connected: True). 

## Perform Initial Registration and Ensure Real-time Pipeline Provides Sensible Data
1. Registration check. 
Sanity check for data quality (revise stimulus and runNeurofeedbackVerify scripts to do this). 
How to run actual study. (Three separate streams - stimulus presentation, rt data collection, q+_TFE). 
Also add suggested scanner protocol (SBREF; Verification run; SBREF; Run1; SBREF; Run2; etc.) 