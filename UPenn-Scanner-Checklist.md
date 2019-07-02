This page outlines all the steps necessary to initialize a real-time FMRI session AT THE SCANNER. This is not the pre-scanner checklist. 

**Prior to heading down to the scanner (ideally several days in advance), ensure pre-scanner checklist is done.**

## Gather Equipment and Initialize Computers and Matlab
1. Gather equipment: 
    1. Realtime-computer
        1. Realtime GKA37 MacBookPro 
        2. Charger  
        3. Crossover Ethernet Cable
        4. Ethernet-to-USB-C adapter. 
    2. Stimulus-computer (at-scanner computer)

2. Log in as nfuser. (Ask GKA for password). 
3. Plug crossover ethernet cable into any available ethernet port on the ethernet switch. (The switch is located behind the computer monitor that is on your left as you face the scanner. The switch itself is mounted on the underside of the shelf at about eye level). 
4. Boot Matlab on realtime-computer and stimulus-computer then run `tbUseProject('neurofeedback');`
5. Verify that the scanner computer is mounted (check the neurofeedbackLocalHook for the mount point, but default is `/tmp/realTime/RTexport_Current/`
6. Verify that the parallel pool has started and is running. (`gcp` should have output - Connected: True). 

## Ensure Real-time Pipeline Provides Sensible Data
1. On the realtime-computer, in `runNeurofeedback.m`, run example #2 - Sanity check. If using an SBREF, fill out the SBREF pointing to the DICOM number on the server. (Or, separately, download and convert that file to NIFTI, to ensure it is the SBREF). Once the registration has been verified by eye, press 't' (or wait for scanner to trigger, if using scanner trigger) to begin the real-time directory checking. 
2. On the stimulus-computer, in `runStimulusSequence.m`, run example #2 - Sanity Check. 
3. As the stimulus sequence runs (alternating 12s trials of baseline followed by flashing), verify that the figure displays V1 signal oscillation. [NOTE: I HAVE NOT VERIFIED THAT THIS QUALITATIVE CHECK WORKS. THIS NEEDS TO BE ACTIVELY LOOKED AT]. 

## Run the Q+ Study 
1. On the realtime-computer, in `runNeurofeedback.m`, run example #3 - Q+. If using an SBREF, follow step 1 in the previous section. 
2. On the realtime-computer, start a new instance of Matlab [CTRL+click on Matlab icon; Open Additional Instance] and run `tbUseProject('neurofeedback')`. 
3. On the realtime-computer, in the new instance of Matlab, run `runRealtimeQuestTFE.m`. 
