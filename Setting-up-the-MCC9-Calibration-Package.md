## Setting up the MCC9 Calibration Package

1. Create the directory to hold your development area scripts as well as the parent directory to the development area.
```
mkdir /uboone/app/users/$USER/uboonecode_v08_00_00_57
```
2. create the setup script to source the uboone environment:
```
#!/bin/bash
source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone_mcc9.sh
setup uboonecode v08_00_00_57 -q e17:prof
export MY_DEV_AREA=/uboone/app/users/$USER/uboonecode_v08_00_00_57/
source $MY_DEV_AREA/dev/localProducts*/setup
```
and place it under the `/uboone/app/users/$USER/uboonecode_v08_00_00_57` directory.

3. source the script:
```
source /uboone/app/users/$USER/uboonecode_v08_00_00_57/setup.sh
```
Note that you will see an error coming from the last line of the script because you haven't created the development area just yet. Note that this should be a one-time error which you should not see again once your development area has been set up.

4. Creata the development area where you are going to work on the update to the codes as well as the place to launch the grid jobs: 
```
mkdir /uboone/app/users/$USER/uboonecode_v08_00_00_57/dev
cd /uboone/app/users/$USER/uboonecode_v08_00_00_57/dev
mrb newDev
```

5. Source the setup script again to setup your local products:
```
source /uboone/app/users/$USER/uboonecode_v08_00_00_57/setup.sh
```

6. Now you are ready to checkout several packages that you will need to run the calibration:
```
cd $MRB_SOURCE
mrb g ubana
mrb g uboonecode
mrb g larreco
```

7. Checkout the customized packages needed to run the calibration
```
cd $MRB_SOURCE/ubana
git remote update
git checkout -b feature/wospakrk_SCET0calib origin/feature/wospakrk_SCET0calib

cd $MRB_SOURCE/uboonecode
git remote update
git checkout -b feature/wospakrk_SCET0calib origin/feature/wospakrk_SCET0calib

cd $MRB_SOURCE/larreco
git remote update
git checkout -b feature/wospakrk_SCET0calib origin/feature/wospakrk_SCET0calib
```

8. Move to $MRB_BUILDDIR to build all the code you just grabbed. The compilation and installation usually take a while, so it's recommended that you do this on the uboonebuild01@fnal.gov machine to get the maximum number of cores and multithreaded the compilation/installation.
```
cd $MRB_BUILDDIR
mrbsetenv
mrb install -j 16
mrbslp
```
Note that if you are not on the build machine, then the maximum number of cores that you can supply for the code above is `-j 4`

## Quick Start
Once you are done with all of the above steps, then the next time you log in into the uboone machine, you can set up this environment just by doing the following. (you can also put this in the setup script for ease of use)

```
cd /uboone/app/users/$USER/uboonecode_v08_00_00_57/dev
source ../setup.sh
```

If you've made changes and want to recompile:
```
cd $MRB_BUILDDIR
mrb install
```
