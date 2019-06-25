This page outlines all the steps necessary to initialize a real-time FMRI session AT THE SCANNER. This is not the pre-scanner checklist. 

1. Ensure pre-scanner checklist is done. 
2. Necessary equipment: realtime GKA37 MacBookPro + bag + charger + crossover Ethernet cable + ethernet-to-USB-C adapter. 
3. Log in as nfuser. (Ask GKA for password). 
4. Plug crossover ethernet cable into any available ethernet port on the ethernet switch. (The switch is located behind the computer monitor that is on your left as you face the scanner. The switch itself is mounted on the underside of the shelf at about eye level). 
5. Boot Matlab. `tbUseProject('neurofeedback');`
6. Verify that the scanner computer is mounted (check the neurofeedbackLocalHook for the mount point, but default is `/tmp/realTime/RTexport_Current/`
7. Verify that the parallel pool has started and is running. (`gcp` should have output - Connected: True). 
8. 