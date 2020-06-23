## HYCOM Application

This document aims to provide brief information about coupling HYCOM regional application with data components through the use of Community Data Models for Earth Prediction Systems ([CDEPS](https://github.com/ESCOMP/CDEPS)), Common Infrastructure for Modeling the Earth ([CIME](http://esmci.github.io/cime/versions/ufs_release_v1.0/html/index.html)) Case Control System (CCS) and Community Mediator for Earth Prediction Systems ([CMEPS](https://github.com/ESCOMP/CMEPS)). The purpose of this work is to demonstrate the use of data models to support hierarchical model development of the fully coupled atmosphere-ocean configuration to be used in NOAA's Hurricane Analysis and Forecast System (HAFS). A data atmosphere is used in place of the active UFS atmosphere in order to develop the CMEPS coupling with HYCOM without needing to run the active atmosphere.

CMEPS is a NUOPC-compliant mediator component used for coupling Earth system model components. It is currently being used in NCAR's Community Earth System Model ([CESM](http://www.cesm.ucar.edu)) and NOAA's subseasonal-to-seasonal coupled system ([UFS-S2S](https://github.com/ufs-community/ufs-s2s-model)).

## Components

| **Component**       | **Model**       | **Repository / Branch** |
|---------------------|:---------------:|:------------------------:|
|**ATM**              | DATM            | [ESCOMP/CDEPS](https://github.com/ESCOMP/CDEPS/commit/c0eec95ded7aeea450800c8d6eb3425c0de89912) | 
|**OCN**              | HYCOM           | [hafs-community/HYCOM-src](https://github.com/hafs-community/HYCOM-src/commit/4bd4979824643c98fb8c2b95609b4839f22f5b0b) |
|**ICE**              | DICE            | [ESCOMP/CDEPS](https://github.com/ESCOMP/CDEPS/commit/c0eec95ded7aeea450800c8d6eb3425c0de89912) |
|**CIME case control**|                 | [ESMCI/cime](https://github.com/ESMCI/cime/commit/b3fb69d87909baa542499363b8dddb2174d83ae4) |
|**CMEPS mediator**   |                 | [ESCOMP/CMEPS](https://github.com/ESCOMP/CMEPS/commit/70b5daa1b428543fcc1d8d3776a95db631414d37) |                               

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

The current application supports two different data atmosphere,

* **CORE.2 NYF (Normal Year Focing)** - This dataset provides one normal year of forcing for ocean-ice simulations. The temporal resolution of the data is monthly. Details are provided in the Large and Yeager (2004) report. It currently supports two resolution;
	* T62 ~ 210 km at Eq.
	* TL319 ~ 55 km at Eq.
* **ECMWF's ERA5 Reanalysis** - The data cover the Earth on a 30km grid and resolve the atmosphere using 137 levels from the surface up to a height of 80km. ERA5 includes information about uncertainties for all variables at reduced spatial and temporal resolutions. The temporal resolution of the data is hourly.
    * T639 ~ 30 km at Eq.

### HYCOM with data atmosphere (no ice)

```
# get app
$ git clone https://github.com/ESCOMP/ufs-hafs-app.git

# checkout components
$ cd ufs-hafs-app
$ ./manage_externals/checkout_externals

# create case
$ cime/scripts
# OPTION 1: CORE.2 NYF with T62 spatial resolution (monthly)
$ CIME_MODEL=ufs ./create_newcase --compset CHYCOM_NYF --res T62_Atlantic8 --case Dorian_C --mpilib impi --driver nuopc
# OPTION 2: CORE.2 NYF with TL319 spatial resolution (monthly)
$ CIME_MODEL=ufs ./create_newcase --compset CHYCOM_NYF --res TL319_Atlantic8 --case Dorian_C --mpilib impi --driver nuopc
# OPTION 3: ERA5 with TL639 spatial resolution (hourly)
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

# OPTIONAL: enable coupler history output
$ ./xmlchange HIST_OPTION=nsteps
$ ./xmlchange HIST_N=1

# build case
./case.build

# submit job
./case.submit
```

### HYCOM with data atmosphere and ice (not fully tested!)

```
# get app
$ git clone https://github.com/ESCOMP/ufs-hafs-app.git

# checkout components
$ cd ufs-hafs-app
$ ./manage_externals/checkout_externals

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

### Known Issues and Limitations

* Currently, HYCOM CIME interface supports autogeneration of two main configuration files.
  * blkdat.input
  * ESMF/NUOPC attibutes to run model in coupled mode. It is included into CMEPS nuopc.runconfig file.
  * hycom\_settings, limits, patch\_input and ports\_input need to be supported by CIME but currently not included due to the lack of documentation about those configuration files.

* The current implementation of the application uses fixed number of PEs for active HYCOM (set to 120 for Hurricane Dorian use case). To change the domain decomposition in HYCOM side, the related configuration files such as **patch.input** need to be handled by the CIME.

* Need to improve CIME/CMEPS unit handling in data components. Currently a new CPP flag (DATM) is defined in HYCOM cap to use correct units for precipitation field when it is coupled with the data atmosphere. 

* The optional atmosphere-ocean flux calculation can be added to CIME data components (i.e. data atmosphere) to eliminate usage of atmosphere-ocean flux calculation in CMEPS mediator. This is currently required to calculate wind stress components from the surface wind components.

* The ground temperature (gt, inst\_temp\_height\_surface) required by the HYCOM interface can not be provided by the CIME data atmosphere due to the missing field in the CORE2\_NYF dataset. The ground temperature field is removed from the exchange field list in HYCOM cap.