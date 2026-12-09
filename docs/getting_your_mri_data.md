---
layout: default
title: Data Organization
parent: Data Analysis
nav_order: 6
---

# Getting your MRI data

## cfmm2bids (recommended)
This is a tool developed by the Khan lab to automate pulling dicoms from the server, convert them to NIFTI, and save into BIDS format.

1. Before starting, you need to have access to the CFMM dicom server. Try manually downloading a DICOM for your project at [https://dicom.cfmm.uwo.ca/dm/](https://dicom.cfmm.uwo.ca/dm/)->"Dicom Data Brower" to see.
   - if you do not have access, ask CB to add you to the project.

2. Follow installation instructions found in README at [https://github.com/khanlab/cfmm2bids/](https://github.com/khanlab/cfmm2bids/) (Under "Usage" heading), with potentially one exception:
   - you will not need to install pixi if running on CBS infrastructure. Just use `module load pixi` to make pixi available.

3. Read the whole README for cfmm2bids

4. Usage of cfmm2bids requires your UWO credentials. You can put them in a file called ~/.uwo_credentials
   - create it with username in first line and pw in 2nd
   - IMPORTANT: after creating it, use `chmod go-rw ~/.uwo_credentials` to make it so only you have read privileges
     - you can delete that file after completing the run of cfmm2bids

5. For a new study, there are two files you'll need to create: a config file, and (likely but not necessarily) a heuristic file:
   - The config file sets cfmm2bids options. 
   - the heuristics file defines mapping of the acquisitions to bids-compliant filenames.
   
6. Config: getting started
   - To start, pick a config file most similar to your study, and make a copy as a starting point. We will make basic modifications and then download DICOMs for a single subject.
     - adjust directories: `final_bids_dir`, all directories listed under `stages`, `download_cache`
       - if on CBS, they should be directories in the PI share, and not your home directory where space is a concern
       - e.g.: `final_bids_dir: "/nfs/baron/studyData/mouseAging/exvivo/bids"`
         ```
         stages:
          query: "/nfs/baron/studyData/mouseAging/exvivo/sourcedata/cfmm2bids/results/0_query"        # Query results (studies.tsv)
          <use similar format for the rest of the entries>
         ```
      - e.g., `download_cache: "/nfs/baron/studyData/mouseAging/exvivo/sourcedata/cfmm2bids/results/download_cache"`
     - adjust `study_description` for your study
     - adjust `study_date` to be just one date with one subject for initial testing
     - if this is for bruker data, set `extract_metadata: true`. This enables collecting information from dicom headers that normal conversion misses (e.g., .bmat for dMRI, .freqs etc for our custom dMRI bruker sequence)
     - if you have complex recons from the Bruker scanner that you want to process, we need to enable fixes to avoid crashes of dcm2niix (which is used to convert dicoms to nifti by cfmm2bids), and also need to perform coil combination since Bruker separates coils when you request complex data.
       ```
       prep_dicom: true
       recon:
         coil_combine: true
         dsamp_combine: true
       ```
7. Get some data to help build your own heuristic
   - perform only the download stage (see cfmm2bids README for how to do this)
     - always start with flag `--dry-run` flag, then remove and run for real if thats okay
     - e.g., `pixi run snakemake download --configfile config/mouseaging/config_aging_exvivo_15T.yml --cores all --dry-run`

8. Use heudiconv on the tar file in downloads to see what you can use to identify scans in the heuristic. Use the version of heudiconv included in cfmm2bids.
   - e.g., `pixi run heudiconv --files /path/to/dicoms.tar -o /localscratch/test -c none -f convertall -s 'test' --bids notop` 
     - for Bruker enhancd dicoms, also add in flags: ` --minmeta --use-enhanced-dicom`
     - for info about all thouse options, use `pixi run heudiconv --help`
       - `-c none` prevents actual conversion to nifti, because for this step all we care about is metadata that it collects.
     - this will create a file `/localscratch/test/.heudiconv/*/dicominfo.tsv`, which is what you'll use to help create your heuristic.

9. Copy then modify existing heuristic 
   - some heuristic files are located in the heuristics folder of cfmm2bids. start with one for the same system (e.g., bruker or siemens) that has some overlap with the scans you acquired (e.g., dwi, megre, etc).
   - change the heuristic file that your config file uses (via `heuristic`) to your new one
   - there are various fields in the `seqinfo` object in the heuristic file you can access to determine which scan is which (within the `infotodict` function)
     - the different fields are listed in the top row of the dicominfo.tsv file you created above
   - usually the "series_description" flag is the goto field, but there may be dicoms with that repeated, necessitating using that in combination with other fields.
   - considerations for bruker complex data
     - the prepdicom stage will split the dicoms by real and imag channels and update the "image_type" entry in dicominfo.tsv to have either "REAL" or "IMAGINARY" in it. Therefore, your heuristic should search for that to separate real and imaginary nifti files (see baron_mouseaging.py for an example). 
     - The image_type does not contain "REAL" or "IMAGINARY" in the original complex dicom in the original downloaded .tar, so using these flags also prevents the complex dicom and split dicoms (representing the same scan) both getting flagged for conversion by the heuristic.
   - all your filename keys should include `_run-{item:01d}`, because you never know when a scan might be repeated.
     - also, the double sampling recon requires this (an error will be thrown if not)

10. run up to the convert stage in cfmm2bids to test as you modify/add entries to the heuristic file.
    - e.g., `pixi run snakemake convert ...`
    - you may want to use the `--notemp` option while setting up and testing to reduce unnecessary rerunning of stages

11. When running the full snakemake pipeline, you may enounter bids validation errors. Read the html report in the results for the fix stage to learn the source of the error.
    - the fix stage is designed to help solve some of these issue, such as how BIDS requires MT to be split into MTon and MToff files instead of having both in one 4D nifti
    - if all else fails, you can add the file prefix to your bidsignore within via the config. e.g.:
      ```
      bidsignore:
        - '*_MEGRE.*' # ignored because we save as single file with 11 echoes in 4th dim, instead of bids-compliant one file per echo.
      ```

12. Once cfmm2bids has been fully run and you're satisfied with everything, you can delete the contents of the folder you specified for the `download_cache`. If you are continuing to run the pipeline as new subjects come in, you can change the `download_cache` directory to something in `localscratch` (e.g., `/localscratch/tmp_<nameofstudy>`), where it will periodically be deleted automatically


### OLD
1. Easiest to do from CBS server (see Servers page), because everything is pre-installed
    - containers for cfmm2tar and tar2bids are located in /srv/containers
2. Use the Khan lab cfmm2tar tool to download the dicoms from the server
    - Best practice: save the call you're using in a clearly named file in your project directory (e.g., "run_cfmm2tar.sh")
    - test with a single date (-d flag) before pulling a whole study
    - use `apptainer run /srv/containers/cfmm2tar_<version>.sif -h` to get help text, where `version` is the version number 
      - you can check the versions that are available by looking in the /srv/containers directory
    - Example call: `apptainer run --bind /cifs/baron/studyData/morrow_ADD/dataTar:/dataTar /srv/containers/cfmm2tar_v1.0.0.sif -p 'Morrow^ADD-MRI' /dataTar`
3. Use the Khan lab "tar2bids" tool to convert the dicoms to NIFTI, organized in the BIDS format
    - Best practice: save the call you're using in a clearly named file in your project directory (e.g., "run_tar2bids.sh")
    - call with the no flags for help information. e.g. `apptainer run /srv/containers/tar2bids_v0.3.0.sif`
    - the rules for naming of files based on the metadata from the scanner can be supplied via a "heuristic" file supplied via the `-h` option
      - the default one created by the Khan lab will work for most standard scans
        - our advanced diffusion scans will just be given generic dwi names that do not reflect things like b-tensor encoding or ogse
      - if you supply a file, it replaces the default, so you'll have to redefine the rules for rest of the scans too
        - the heuristic is saved in the "code" directory that is outputted, so you can run tar2bids with the default heuristic in a sample subject, then modify the heuristic file it creates
          - the metadata is saved in a "dicominfo.tsv" file in the same folder, which you can use to create your own rules


## Manual download of Dicoms 
Go to [https://dicom.cfmm.uwo.ca/dm/](https://dicom.cfmm.uwo.ca/dm/) and follow the directions.
  - you'll need to convert to NIFTI for most tools. You can use "dcm2niix" from the command line to do so. 
    - check help with `dcm2niix -h`

## Raw Data
1. Tech will transfer data to the lab's CBS server allocation. This is mounted on baron1 at /srv/bmisrv_baron
2. The data will be in the folder "cfmm_data" on our CBS data share, which is at /cifs/bmisrv_baron/cfmm_data on most systems
3. Move the data from cfmm_data to the appropriate long term storage location (likely a trainee specific folder or studyDataRaw)

# Data Organization
TODO: describe organization. e.g., bids etc.