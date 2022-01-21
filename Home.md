Welcome to the uBooneCalibration wiki!

# Example: How to submit calibration jobs to the grid

1. create the directory to hold the your development area scripts as well as the parent directory to the development area
```mkdir /uboone/app/users/$USER/uboonecode_v08_00_00_57```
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
```source /uboone/app/users/$USER/uboonecode_v08_00_00_57/setup.sh```
Note that you will see an error coming from the last line of the script because you haven't created the development area just yet. Note that this should be a one-time error which you should not see again once your development area has been set up.

4. Creata the development area where you are going to work on the update to the codes as well as the place to launch the grid jobs: 
```
mkdir /uboone/app/users/$USER/uboonecode_v08_00_00_57/dev
cd /uboone/app/users/$USER/uboonecode_v08_00_00_57/dev
mrb newDev
```

5. Source the setup script again to setup your local products:
```source /uboone/app/users/$USER/uboonecode_v08_00_00_57/setup.sh```
6. Now you are ready to checkout several packages that you will need to run the calibration:
```
cd $MRBSRC
mrb g ubana
mrb g uboonecode
mrb g larreco
```
7. Now you want to checkout the customized packages needed to run the calibration
```
cd ubana

