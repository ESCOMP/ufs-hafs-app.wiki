## Coupling HYCOM with CDEPS data components

This document aims to provide brief information about coupling HYCOM regional application with data components through the use of Community Data Models for Earth Prediction Systems ([CDEPS](https://github.com/ESCOMP/CDEPS)), Common Infrastructure for Modeling the Earth ([CIME](http://esmci.github.io/cime/versions/ufs_release_v1.0/html/index.html)) Case Control System (CCS) and Community Mediator for Earth Prediction Systems ([CMEPS](https://github.com/ESCOMP/CMEPS)). The purpose of this work is to demonstrate the use of data models to support hierarchical model development of the fully coupled atmosphere-ocean configuration to be used in NOAA's Hurricane Analysis and Forecast System (HAFS). A data atmosphere is used in place of the active UFS atmosphere in order to develop the CMEPS coupling with HYCOM without needing to run the active atmosphere.

CMEPS is a NUOPC-compliant mediator component used for coupling Earth system model components. It is currently being used in NCAR's Community Earth System Model ([CESM](http://www.cesm.ucar.edu)) and NOAA's subseasonal-to-seasonal coupled system ([UFS-S2S](https://github.com/ufs-community/ufs-s2s-model)).

## Components

| **Component**       | **Model**       | **Repository / Branch** |
|---------------------|:---------------:|:------------------------:|
|**ATM**              | DATM            | [ESCOMP/CDEPS](https://github.com/ESCOMP/CDEPS) - master branch (cfc5345) | 
|**OCN**              | HYCOM           | [hafs-community/HYCOM-src](https://github.com/hafs-community/HYCOM-src.git) - feature/NUOPC_merged branch (28b84ce) |
|**ICE**              | DICE            | [ESCOMP/CDEPS](https://github.com/ESCOMP/CDEPS) - master branch (cfc5345) |
|**CIME case control**|                 | [ESMCI/cime](https://github.com/ESMCI/cime) - ufs_fix branch (339f531) |
|**CMEPS mediator**   |                 | [ESCOMP/CMEPS](https://github.com/ESCOMP/CMEPS) - master branch (7654038)|                               

## Supported Compsets

The current application supports two different compset,

* Active ocean with data atmosphere
* Active ocean with data atmosphere and ice

When case is created, the following configuration options are set by HYCOM CIME interface automatically.

```
$ ./xmlchange RUN_STARTDATE=2019-08-29
$ ./xmlchange START_TOD=0
$ ./xmlchange DATM_PRESAERO=none
$ ./xmlchnage COUPLING_MODE=hafs
```
## Supported Data Streams

The current application supports following data atmosphere,

* **ECMWF's ERA5 Reanalysis** - The data cover the Earth on a 30km grid and resolve the atmosphere using 137 levels from the surface up to a height of 80km. ERA5 includes information about uncertainties for all variables at reduced spatial and temporal resolutions. The temporal resolution of the data is hourly.
    * T639 ~ 30 km at Eq.

### HYCOM with data atmosphere (no ice)

```
# get app
$ git clone https://github.com/ESCOMP/ufs-hafs-app.git

# checkout components
$ cd ufs-hafs-app
$ git checkout hafs-0.1.0
$ ./manage_externals/checkout_externals

# create link under src/ directory (this is required beacuse HAFS app does not follow common convention in directory naming)
$ mkdir src
$ cd src
$ ln -fs ../HAFS/sorc/hafs_forecast.fd model

# create case
$ cd cime/scripts
# ERA5 with TL639 spatial resolution (hourly)
$ CIME_MODEL=ufs ./create_newcase --compset CHYCOM_ERA5 --res TL639_Atlantic8 --case Dorian_C --mpilib impi --driver nuopc

# setup case
$ cd Dorian_C
$ ./case.setup

# OPTIONAL: change simulation lenght (following command sets to 1 day, the default is 126 hours)
$ ./xmlchange STOP_OPTION=nhours
$ ./xmlchange STOP_N=24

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

### HYCOM with data atmosphere and ice

Note that this configuration is not tested fully with the latest version of the application.

```
# get app
$ git clone https://github.com/ESCOMP/ufs-hafs-app.git

# checkout components
$ cd ufs-hafs-app
$ git checkout hafs-0.1.0
$ ./manage_externals/checkout_externals

# create link under src/ directory (this is required beacuse HAFS app does not follow common convention in directory naming)
$ mkdir src
$ cd src
$ ln -fs ../HAFS/sorc/hafs_forecast.fd model

# create case
$ cime/scripts
# OPTION 1: CORE.2 NYF with T62 spatial resolution (monthly)
$ CIME_MODEL=ufs ./create_newcase --compset CHYCOM_NYF_DICE --res T62_Atlantic8 --case Dorian_C_wICE --mpilib impi --driver nuopc
# OPTION 2: CORE.2 NYF with TL319 spatial resolution (monthly)
$ CIME_MODEL=ufs ./create_newcase --compset CHYCOM_NYF_DICE --res TL319_Atlantic8 --case Dorian_C_wICE --mpilib impi --driver nuopc

# setup case
$ cd Dorian_C_wICE
$ ./case.setup

# OPTIONAL: change simulation lenght (following sets to 1 day, the default is 126 hours)
$ ./xmlchange STOP_OPTION=nhours
$ ./xmlchange STOP_N=24

# OPTIONAL: adjust settings related with ESMF loging and job wall clock time
$ ./xmlchange JOB_WALLCLOCK_TIME=00:10:00
$ ./xmlchange CREATE_ESMF_PET_FILES=TRUE

# OPTIONAL: enable coupler history output
./xmlchange HIST_OPTION=nsteps
./xmlchange HIST_N=1

# build case
./case.build

# submit job
./case.submit
```

### Initial validation with ERA5 dataset

The initial results of sea surface temperature (SST) for HYCOM coupled with ERA5 data atmosphere can be seen in Fig. 1a (2019-08-29) and 1b (2019-09-02). In this case, the model results are compared with the available observation (OBS, [GHRSST](https://www.ghrsst.org)), standalone HYCOM simulation forced with GFS v15 (GFS) and HYCOM coupeld with CDEPS data atmosphere using ERA5 dataset (ERA). As it can be seen that, the ERA simulation is able to reproduce main spatial and temporal characteristics of both observational data and model forced with GFS v15 output.

|   |
|:-:|
| <img src="images/Fig_01_20190829.png"> |
| *Figure 1a: Daily average sea surface temperature (SST) and time-series. The grey shaded area in the time series show the time period (2019-08-29) that is used to calculate daily avarage for spatial plot. The black box in the spatial plot indicates the sub-region that is used to caluclate the time-series.* |
| <img src="images/Fig_01_20190902.png"> |
| *Figure 1b: Daily average sea surface temperature (SST) and time-series. The grey shaded area in the time series show the time period (2019-09-02) that is used to calculate daily avarage for spatial plot. The black box in the spatial plot indicates the sub-region that is used to caluclate the time-series.* | 

### Known Issues and Limitations

* The HYCOM CIME interface is updated to handle all namelist files except **ports\_input**, which is used to define open-boundaries.
  * The auto-generation of patch\_input is now supported by using [HYCOM-tools](https://github.com/HYCOM/HYCOM-tools). The installation of the HYCOM-Tools is the user responsibility and **HYCOM\_TOOLS\_PATH** environment variable need to be set to point to top level HYCOM-tools directory. The standard output of _partit_ command is written to $RUNDIR/partit\_log.txt.

  * The custom **ports\_input** can be provided to the HYCOM by putting it into `$CASEROOT/SourceMods/src.hycom` directory, otherwise the CIME interface tries to find the **ports\_input** in the `$DIN\_LOC\_ROOT/hafs/dorian` directory. If **HYCOM\_TOOLS\_PATH** is provided, then **topo\_ports** utility is used to check the integrity of the **ports\_input** file. The standard output of _topo\_ports_ command is written to $RUNDIR/topo\_ports\_log.txt.
 
  * The hycom\_settings is not handled by the CIME CSS because it is not used by the model.