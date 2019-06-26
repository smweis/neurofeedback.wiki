A plain English explanation of how the pipeline works. 

The logic is to use an ROI mask in subject's own functional space on each DICOM acquired. Processing then proceeds on that masked volume. 

Before the scan, you should have collected a T1w anatomical image and a scout T2*w image. You should also have identified the ROIs you are interested in analyzing and collected those. (Note: the pipeline is only set up now to collect real-time data for one ROI at a time.) The ROI should be registered into the subject's scout T2*w space. 

At the start of each run, the ROI (now in subject's scout EPI space) is registered to either the first DICOM collected during the session (default), or to a single-band reference image collected during that session. The ROI is now in the subject's T2*w space for that run. [No motion correction is applied at this stage of the real-time pipeline]. 

Once the ROI is registered, the real-time acquisition can begin. As data are collected by the scanner, the raw DICOMs are dumped into a directory that is named with information about the scan. 

The real-time pipeline will check the scanner directory for new files every .01 seconds. Any new raw DICOMs (no matter how many there are since the last check) are downloaded to the local machine into a scratch directory and converted to NIFTIs. (This process happens in parallel, using Matlab's Parallel Computing Toolbox, so each DICOM is converted in a separate thread). 

Each NIFTI is loaded into Matlab, and masked using the registered ROI. 

In principle, any processing can now be performed on the masked ROI, but it has undergone no pre-processing. 

The real-time pipeline default is to average the masked data and save it in a subject-and-run-specific file called mainData.mat. The result is a timeseries of average signal from an ROI. Note, because the DICOMs are processed in parallel, the timeseries is actually stored as a set of vectors within a cell-array. So, if the pipeline receives 4 DICOMs in one batch, then 5 DICOMs, mainData.mat would store the averaged signal from each DICOM as `{[155,131,522,100],[220,144,333,103,331]}`.