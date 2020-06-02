## HYCOM Application

This document aims to provide brief information about coupling HYCOM regional application with data components through the use of Common Infrastructure for Modeling the Earth ([CIME](http://esmci.github.io/cime/versions/ufs_release_v1.0/html/index.html)) Case Control System (CCS) and Community Mediator for Earth Prediction Systems ([CMEPS](https://github.com/ESCOMP/CMEPS)). 

CMEPS is a NUOPC-compliant mediator component used for coupling Earth system model components. It is currently being used in NCAR's Community Earth System Model ([CESM](http://www.cesm.ucar.edu)) and NOAA's subseasonal-to-seasonal coupled system ([UFS-S2S](https://github.com/ufs-community/ufs-s2s-model)).

## Components

| **Component**       | **Model**       | **Repository / Branch** |
|---------------------|:---------------:|:------------------------:|
|**ATM**              | DATM            | [CIME](https://github.com/ESMCI/cime.git) (ufs-hafs-app_updated, based on master - Apr 15) | 
|**OCN**              | HYCOM           | [HYCOM](https://github.com/hafs-community/HYCOM-src.git) (ufs-hafs-app_updated) |
|**ICE**              | DICE            | [CIME](https://github.com/ESMCI/cime.git) (ufs-hafs-app_updated, based on master - Apr 15) |
|**CIME CCS**         |                 | [CIME](https://github.com/ESMCI/cime.git) (ufs-hafs-app_updated, based on master - Apr 15) |
|**CMEPS mediator**   |                 | [CMEPS](https://github.com/ESCOMP/CMEPS.git) (ufs-hafs-app_updated, based on master - Apr 10) |                                 

## Supported Compsets

The current application supports two different compset,

* Active ocean with data atmosphere
* Active ocean with data atmosphere and ice

and two different resolution is also supported by the data atmosphere,

* T62 ~ 210 km at Eq.
* TL319 ~ 55 km at Eq.

When case is created, the following configuration options are set by HYCOM CIME interface automatically.

```
$ ./xmlchange RUN_STARTDATE=2019-08-29
$ ./xmlchange START_TOD=0
$ ./xmlchange DATM_PRESAERO=none
$ ./xmlchnage COUPLING_MODE=hafs
```

### HYCOM with data atmosphere (no ice)

```
# get app
$ git clone https://github.com/ESCOMP/ufs-hafs-app.git

# checkout components
$ cd ufs-hafs-app
$ ./manage_externals/checkout_externals

# create case
$ cime/scripts
# OPTION 1: spatial resolution for data atmosphere is T62
$ CIME_MODEL=ufs ./create_newcase --compset CHYCOM_NYF --res T62_Atlantic8 --case Dorian_NYF_C --mpilib impi --driver nuopc
# OPTION 2: spatial resolution for data atmosphere is TL319
$ CIME_MODEL=ufs ./create_newcase --compset CHYCOM_NYF --res TL319_Atlantic8 --case Dorian_NYF_C --mpilib impi --driver nuopc

# setup case
$ cd Dorian_NYF_C
$ ./case.setup

# disable usage of static mapping files among the atm and ocn model components
# OPTION 1: multiple command version
$ ./xmlchange ATM2OCN_FMAPNAME=unset
$ ./xmlchange ATM2OCN_VMAPNAME=unset
$ ./xmlchange ATM2OCN_SMAPNAME=unset
$ ./xmlchange OCN2ATM_FMAPNAME=unset
$ ./xmlchange OCN2ATM_SMAPNAME=unset
# OPTION 2: single command version
$ ./xmlchange OCN2ATM_FMAPNAME=unset,OCN2ATM_SMAPNAME=unset,ATM2OCN_FMAPNAME=unset,ATM2OCN_SMAPNAME=unset,ATM2OCN_VMAPNAME=unset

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
$ CIME_MODEL=ufs ./create_newcase --compset CHYCOM_NYF_DICE --res T62_Atlantic8 --case Dorian_NYF_C.DICE --mpilib impi --driver nuopc

# setup case
$ cd Dorian_NYF_C.DICE
$ ./case.setup

# disable usage of static mapping files among the atm and ocn model components
$ ./xmlchange ATM2OCN_FMAPNAME=unset
$ ./xmlchange ATM2OCN_VMAPNAME=unset
$ ./xmlchange ATM2OCN_SMAPNAME=unset
$ ./xmlchange OCN2ATM_FMAPNAME=unset
$ ./xmlchange OCN2ATM_SMAPNAME=unset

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

* In the current implementation, the data atmosphere provides forcing data (CORE2\_NYF Coordinated Ocean-ice Reference Experiments - CORE - Version 2 Normal Year Forcing) to ocean component in a very coarse temporal resolution (monthly). 
	*  This is because CIME data component mainly designed for climate applications. The high-resolution (both in temporal and spatial scale) state-of-art reanalysis datasets need to be supported by CIME for regional applications such as HYCOM and MOM6.
	*  The possible candidates are [ERA5](https://cds.climate.copernicus.eu/cdsapp#!/dataset/reanalysis-era5-pressure-levels?tab=overview), [MERRA2](https://disc.gsfc.nasa.gov/datasets?keywords=%22MERRA-2%22&page=1&source=Models%2FAnalyses%20MERRA-2), [JRA55](https://jra.kishou.go.jp/JRA-55/index_en.html).

* Currently, HYCOM CIME interface supports autogeneration of two main configuration files.
  * blkdat.input
  * ESMF/NUOPC attibutes to run model in coupled mode. It is included into CMEPS nuopc.runconfig file.
  * hycom\_settings, limits, patch\_input and ports\_input need to be supported by CIME but currently not included due to the lack of documentation about those configuration files.

* The current implementation of the application uses fixed number of PEs for active HYCOM (set to 120 for Hurricane Dorian use case). To change the domain decomposition in HYCOM side, the related configuration files such as **patch.input** need to be handled by the CIME.

* Need to improve CIME/CMEPS unit handling in data components. Currently a new CPP flag (DATM) is defined in HYCOM cap to use correct units for precipitation field when it is coupled with the data atmosphere. 

* The optional atmosphere-ocean flux calculation can be added to CIME data components (i.e. data atmosphere) to eliminate usage of atmosphere-ocean flux calculation in CMEPS mediator. This is currently required to calculate wind stress components from the surface wind components.

* The ground temperature (gt, inst\_temp\_height\_surface) required by the HYCOM interface can not be provided by the CIME data atmosphere due to the missing field in the CORE2\_NYF dataset. The ground temperature field is removed from the exchange field list in HYCOM cap.