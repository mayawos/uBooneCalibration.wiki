## Running calibration jobs on the grid with custom tarball

The XML file to send jobs to the grid can be found in:  `/uboone/app/users/wospakrk/uboonecode_v08_00_00_57/dev/dQdxCrossingMu_anaData.xml`. In this XML there are several fields that are important for launching the jobs.

1. Determining how many jobs to send to the grid:
```
<!ENTITY job_n "3172">
<!ENTITY maxfileperjob_n "10">
```
In the example above the number I put on `job_n` depends on the number of files that a definition has, i.e. the number of files from the SAM definition included here: `<inputdef>bnb_run4a_ext_reco2_v08_00_00_56_run4a_reco2</inputdef>`
You can inquire the number of files of the sam definition by the following command:
```
samweb list-files --summary "defname:bnb_run4a_ext_reco2_v08_00_00_56_run4a_reco2"
```
This will print the following:
```
File count:	31711
Total size:	461700755848
Event count:	86926
```
Using the `File count` information, I know can decide how many files I can send to the grid. The stage to create tuples usually doesn't take a lot of memory/time and generally processing 10 reco2 files is quite efficient. So, the `job_n` field is just `File count/maxfileperjob_n` rounded up.
For test jobs you can just change the `job_n` number to some small number. Test run is useful especially to inform you the average memory and CPU usage so you can adjust these requests to make your grid jobs run more efficiently.

2. Custom tarball
```
 <local>/pnfs/uboone/resilient/users/wospakrk/GridFiles/local_trkdqdx_v57.tar</local>
```
We use tarball to run a customized version of the uboone packages. To create the tarball, you have to finish all the steps in setting up your development area or simply go through the Quick install step, then do the following:
```
cd $MRB_INSTALL
tar -C $MRB_INSTALL -czf local_trkdqdx_v57.tar .
mv -f local_trkdqdx_v57.tar /pnfs/icarus/resilient/users/${USER}/GridFiles/
```
Make sure that you can create a directory under the `/pnfs/icarus/resilient`. Otherwise, ask for permission to create them by contacting Herb Greenlee.

3. Fcl file
```
<fcl>/uboone/app/users/wospakrk/uboonecode_v08_00_00_57/dev/srcs/ubana/ubana/Calibrations/XYZSCET0correction.fcl</fcl>
```
The fcl file above is the local version of the fcl file that I use to run on the grid. If you need to make minor adjustments to the fcl file, it's okay to do it locally before sending the jobs to the grid.
Another fcl file that will be useful for the calibration purpose is the `ubana/Calibrations/calorimetry_test_reco2.fcl` which you can find in the feature branch (`feature/wospakrk_SCET0calib`) of the ubana package. The `calorimetry_test_reco2.fcl` will drop the existing calorimetry data products in the input files and re-run the calorimetry stage by properly correcting the crossing tracks for the T0 and then performing the Space Charge spatial and eventually the pitch correction and it will run the `XYZSCET0correction_module.cc` that will create the `XYZcorrection` tuples that is used for the calibration analysis. In this case you will have to re-evaluate the `job_n` and `maxfileperjob_n`. In the past, I think I usually reduce the `maxfileperjob_n` to 5. Another thing to keep in mind is the wall time and memory (more on that below)

4. Wall time and memory
```
<jobsub>--expected-lifetime=8h --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)' --lines '+FERMIHTC_AutoRelease=True' --lines '+FERMIHTC_GraceMemory=2000' --lines '+FERMIHTC_GraceLifetime=1200'</jobsub>
```
The expected lifetime is the length of time that you expect your job to run on the grid. If you are only using `XYZSCET0correction.fcl` to run your jobs, this usually takes short time to run. In the past I think asking for `--expected-lifetime=3h` is usually adequate, but if you are using the `calorimetry_test_reco2.fcl`, then `--expected-lifetime=8h` is probably a good starting point, since this includes re-running reco2 stage.
As for memory allocation
```<memory>3900</memory>``` (in MB)
12000MB is usually sufficient to run `XYZSCET0correction.fcl` (you see that in the example it's a bit higher, but based on the report that  got from the FIFE team, the jobs only take ~990MiB max). For running `calorimetry_test_reco2.fcl`, I would increase this to 3900MB.

Now that you already know which fields are important for the future jobs launching, you can now submit the jobs with the working XML as follows.
 
1. Jump to the directory where your XML file is located.

2. Run project.py command:
```
project.py --xml <XML file> --stage <stage name> --submit
```
From the XML above this will be:
```
project.py --xml dQdxCrossingMu_anaData.xml --stage ana --submit
```
## Running jobs on the grid with custom tarball


You can monitor your jobs after they are submitted by using:
```
jobsub_q --user ${USER}
```

3. When jobs are completed, you will get an email from the Fermilab FIFE group summarizing the number of jobs that are completed and how many are successful/failed. If the number of jobs that failed < 90%,  look for your logfiles under `<logdir>&log_dir;/ana</logdir>` directory and debug the problem.

4. Once that’s done,
```
project.py --xml dQdxCrossingMu_anaData.xml --stage ana –-check
```
(project.py will check which files failed on the grid and create a list of files that failed to be run in the
makeup jobs)
```
project.py --xml dQdxCrossingMu_anaData.xml --stage ana --makeup
```