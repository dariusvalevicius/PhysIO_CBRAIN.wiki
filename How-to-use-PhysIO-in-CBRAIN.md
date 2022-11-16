This page will walk through the process of running a PhysIO task through the CBRAIN interface.

PhysIO on CBRAIN has two use cases: a BIDS single subject as input (bids_directory), or the individual BOLD and physlog files (manual_input).

## Case 1: BIDS directory

This is currently only supported for Philips and BIDS format physlog files and there are no plans to expand to other file formats. It is recommended to convert your physlog data to BIDS format (.tsv) when organizing your data into a BIDS directory.

### Requirements

- A single file collection, which is either a single BIDS subject or a BIDS dataset.

### Instructions

Select your BIDS single subject directory or dataset and launch TAPAS_PhysIO.

### Task Parameters

- **Use Case:** Select bids_directory.
- **FMRI Input:** Select your BIDS directory.

<img src="https://github.com/dariusvalevicius/PhysIO_CBRAIN/blob/master/docs/guide/physio_bids_1.png" height="450">

### Log file parameters

- Set **Logfile vendor** to "Philips" or "BIDS" depending on the format of your physlog data (.txt or .log for Philips, .tsv for BIDS). 
- Leave **Cardiac logfile**, **Respiration logfile**, and **Cardiac and Respiratory logfile** blank. These will be read automatically from the input directory, assuming that the naming scheme is consistent and BIDS-valid for BOLD files and physlog files.
- For the rest, set the desired parameters.

### Output

The output of BIDS directory processing will have a BIDS-valid derivatives structure. The output data will be nested under derivatives/PhysIO and will have the same directory structure as the input collection.

The [model]_corrected.nii.gz images will be in the place of the rawdata images, and additional PhysIO outputs and diagnostic information will be placed inside subdirectories.

## Case 2: Manual input

This case is similar to the native MATLAB version of PhysIO. The user must separately input an fMRI run and a physlogfile to be analyzed.

### Requirements

- An fMRI run in NIfTI format.
- A physiological logfile containing cardiac and/or respiratory data.

### Instructions

Select your fMRI file and physlogfile and launch TAPAS_PhysIO.

### Task Parameters

- **Use Case:** Select manual_input.
- **FMRI Input:** Select your fMRI file in .nii or .nii.gz format.

### Log file parameters

- Set **Logfile vendor** to the appropriate physlogfile vendor format.
- If your physlogfile contains cardiac data only, select it for **Cardiac Logfile**. If it is respiratory data only, select it for **Respiration Logfile**. OR, if it contains both, select it for **Cardiac and Respiratory File**.

<img src="https://github.com/dariusvalevicius/PhysIO_CBRAIN/blob/master/docs/guide/physio_manual_1.png" height="400">

### Output

The PhysIO output will be placed in a single file collection in your project.