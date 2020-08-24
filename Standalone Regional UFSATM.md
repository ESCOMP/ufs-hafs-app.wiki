## Running regional UFSATM under CIME

This document aims to provide brief information about integrating regional UFSATM setup with CIME interface as a apart of HSUP project.

## Components

| **Component**       | **Model**       | **Repository / Branch** |
|---------------------|:---------------:|:------------------------:|
|**ATM**              | UFSATM            | [HAFS](https://github.com/hafs-community/HAFS.git) - feature/hafs_nogsi branch | 
|**CIME case control**|                 | [ESMCI/cime](https://github.com/ESMCI/cime) - ufs_fix branch (339f531) |                             

## Supported Compsets

The current application only supports one compset,

* Active atmosphere (compset alias, HAFS)

When case is created, the following configuration options are set by UFSATM CIME interface automatically.

```
$ ./xmlchange RUN_STARTDATE=2019-09-01
$ ./xmlchange START_TOD=64800
$ ./xmlchange REST_N=0
```

### Running Standalone regional UFSATM with HAFS configuration

```
# define environment variable to use NEMS driver in compile time
$ export UFS_DRIVER=nems

# get app
$ git clone https://github.com/ESCOMP/ufs-hafs-app.git

# checkout components
$ cd ufs-hafs-app
$ ./manage_externals/checkout_externals

# create link under src/ directory (this is required beacuse HAFS app does not follow common convention in directory naming)
$ mkdir src
$ cd src
$ ln -fs ../HAFS/sorc/hafs_forecast.fd model

# create case
$ cd cime/scripts
$ CIME_MODEL=ufs ./create_newcase --compset HAFS --res C768r --case Dorian_UFSATM --driver nuopc

# setup case
$ cd Dorian_UFSATM
$ ./case.setup

# OPTIONAL: change simulation lenght (following command sets to 6-hours)
./xmlchange STOP_OPTION=nhours
./xmlchange STOP_N=6

# OPTIONAL: adjust settings related with ESMF loging and job wall clock time
$ ./xmlchange JOB_WALLCLOCK_TIME=00:10:00
$ ./xmlchange CREATE_ESMF_PET_FILES=TRUE

# OPTIONAL: enable coupler history output (just for debug purpose)
$ ./xmlchange HIST_OPTION=nsteps
$ ./xmlchange HIST_N=1

# build case
./case.build

# submit job
./case.submit
```