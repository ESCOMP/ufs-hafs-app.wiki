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

When case is created, the following configuration options are set by CIME automatically for testing purpose.

```
$ ./xmlchange RUN_STARTDATE=2019-08-29
$ ./xmlchange START_TOD=0
$ ./xmlchange DATM_PRESAERO=none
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
$ CIME_MODEL=ufs ./create_newcase --compset CHYCOM_NYF --res T62_Atlantic8 --case Dorian_NYF_C --mpilib impi --driver nuopc

# setup case
$ cd Dorian_NYF_C
$ ./case.setup

# disable usage of static mapping files among the atm and ocn model components
$ ./xmlchange ATM2OCN_FMAPNAME=unset
$ ./xmlchange ATM2OCN_VMAPNAME=unset
$ ./xmlchange ATM2OCN_SMAPNAME=unset
$ ./xmlchange OCN2ATM_FMAPNAME=unset
$ ./xmlchange OCN2ATM_SMAPNAME=unset

# OPTIONAL: change simulation lenght
$ ./xmlchange STOP_OPTION=nhours
$ ./xmlchange STOP_N=126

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

### HYCOM with data atmosphere and ice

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

# OPTIONAL: change simulation lenght (it is 
$ ./xmlchange STOP_OPTION=nhours
$ ./xmlchange STOP_N=126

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

* The current data atmosphere provides forcing data to ocean component in a very coarse temporal resolution (monthly). This is beacuse it is desined mainly for climate applications. The high-resolution (both in temporal and spatial) state-of-art reanalysis datasets need to be supported by CIME for regional applications of HYCOM and MOM6. The possible candidates are [ERA5](https://cds.climate.copernicus.eu/cdsapp#!/dataset/reanalysis-era5-pressure-levels?tab=overview), [MERRA2](https://disc.gsfc.nasa.gov/datasets?keywords=%22MERRA-2%22&page=1&source=Models%2FAnalyses%20MERRA-2), [JRA55](https://jra.kishou.go.jp/JRA-55/index_en.html) etc.

* Status of CIME generated HYCOM configuration files:
  * blkdat.input and nuopc attibutes (included into nuopc.runconfig) are handled by CIME
  * hycom\_settings, limits, patch\_input and ports\_input need to be supported by CIME but currently not included due to the lack of documentation about those configuration files and their relation to the blkdat.input

* The current implementation of the application uses fixed number of PEs for HYCOM and it is set to 120. To change the domain decomposition in HYCOM side, a set of configuration files such as **patch.input** need to be modified through the CIME. 

* The aggregation of existing fields that are provided by the CIME data components need to be supported. These fields could be exposed as new fields in the NUOPC layer and it could be transparent from the mediator. For example, existing Faxa\_rainl and Faxa\_rainc fields can be exposed to CMEPS as Faxa\_rain\_total.