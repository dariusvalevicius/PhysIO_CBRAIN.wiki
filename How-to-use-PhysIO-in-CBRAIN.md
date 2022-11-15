This page will walk through the process of running a PhysIO task through the CBRAIN interface.

## Requirements

PhysIO on CBRAIN has two use cases: a BIDS single subject as input (bids_directory), or the individual BOLD and physlog files (manual_input).

## Case 1 usage: BIDS directory

Select your BIDS single subject directory or dataset and launch TAPAS_PhysIO.

This is currently only supported for Philips and BIDS format physlog files and there are no plans to expand to other file formats. It is recommended to convert your physlog data to BIDS format (.tsv) when organizing your data into a BIDS directory.

### Task Parameters

- **Use Case:** Select bids_directory.

- **FMRI Input:** Select your BIDS directory.

### Log file parameters

- Set **Logfile vendor** to "Philips" or "BIDS" depending on the format of your physlog data (.txt or .log for Philips, .tsv for BIDS). 

- Leave **Cardiac logfile**, **Respiration logfile**, and **Cardiac and Respiratory logfile** blank. These will be read automatically from the input directory, assuming that the naming scheme is consistent and BIDS-valid for BOLD files and physlog files.

- For the rest, set the desired parameters.

### Output

The output of BIDS directory processing will have a BIDS-valid derivatives structure. The output data will be nested under derivatives/PhysIO and will have the same directory structure as the input collection.

The [model]_corrected.nii.gz images will be in the place of the rawdata images, and additional PhysIO outputs and diagnostic information will be placed inside subdirectories.



