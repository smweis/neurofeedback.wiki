# Steve TODO
* Create a pre-scanner checklist. 
* Sort incoming directory of DICOMs in `checkForNewDicom.m` to be in order created.
* Add checker script to ensure that SBREF is actually an SBREF (based on dcm header). 
* Add suggested scanner protocol (SBREF; Sanity Check [EPI]; SBREF; Run1; SBREF; Run2; etc.) 
* Figure out a directory on the scanner computer that we can use to save the next stimulus. Then update line 156 of `runRealtimeQuestTFE.m` and lines 293 and 301 on `runStimulusSequence.m` to reflect this directory. 
* Simplify and possibly refactor `registerToFirstDicom.m`
    * Allow for the saving of multiple ROIs. 
* Add functionality for `checkForNewDicom.m` to take in an anonymous scannerFunction (rather than the mean of voxels within an ROI. 
* Ideally, we would amend the script to return a Voxels X Timeseries matrix which we could add to. This would require restructuring `mainData.mat` to store a continuously updating matrix; adding one column per time-point. 
    * Note: Two options to handle multiple ROIs here - multiple .mat files, one per ROI. OR - one matrix and a vector for each ROI serving as a mask on the matrix. (E.g., rows 1:100 could be V1; rows 101:200 could be V2. Then the v1Vector = [ones(1:100), zeros(101:200)]. 
* Figure out why qpFit is broken on the validate_qpDoeSimulate

# Ozzy TODO 
* Create prepForRealtime Flywheel gear resulting in AP/PA retinotopic ROIs. 



# Geoff TODO 


