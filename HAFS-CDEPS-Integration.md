## Data Model Capability in HAFS

This document aims to provide details of integrating the Community Data Models for Earth Prediction Systems ([CDEPS](https://github.com/ESCOMP/CDEPS)) with the [UFS HAFS Model](https://github.com/hafs-community/ufs-hafs-model). The implementation uses the ESMF/NUOPC based Community Mediator for Earth Prediction Systems ([CMEPS](https://github.com/ESCOMP/CMEPS)) as a mediator to couple active model components with data components such as data atmosphere (DATM) and data ocean (DOCN).  CDEPS is integrated directly into the HAFS workflow.

## Components

| **Component**       | **Model**       | **Repository / Branch** |
|---------------------|:---------------:|:------------------------:|
|**DATM**              | CDEPS            | [ESCOMP/CDEPS](https://github.com/ESCOMP/CDEPS) - master branch (e9a9660) | 
|**OCN**              | HYCOM           | [hafs-community/HYCOM-src](https://github.com/hafs-community/HYCOM-src.git) - feature/NUOPC_merged branch (8c7dc09) |
|**MED**              | CMEPS           | [ESCOMP/CMEPS](https://github.com/ESCOMP/CMEPS) - feature/hafs_cdeps branch (c6ca6cd)|
|**DRV**              | NEMS            | [NEMS](https://github.com/uturuncoglu/NEMS.git) - feature/hafs_cdeps branch (32e8357)|

## Supported Compsets

The current implementation only supports the data atmosphere (using ECMWF's [ERA5](https://www.ecmwf.int/en/forecasts/datasets/reanalysis-datasets/era5) Reanalysis) and active HYCOM configuration. This will be extended to run a configuration with the active atmosphere model and data ocean.

## Supported Platforms

The current implementation is tested on the **MSU Orion** platform.

## Supported Data Streams

* Data Atmosphere (DATM):
	* **ECMWF's ERA5 Reanalysis** - The data cover the Earth on a T639 (~ 30 km at Eq.) grid and resolve the atmosphere using 137 levels from the surface up to a height of 80km. ERA5 includes information about uncertainties for all variables at reduced spatial and temporal resolutions. The temporal resolution of the data is hourly.

## Implementation Details and Current Limitations

* The current implementation includes two model components that require the [PIO](https://github.com/NCAR/ParallelIO) library to access (read and write) NetCDF files. In this design, the NEMS build system is modified to link the PIO library packaged with CMEPS to both CMEPS and CDEPS.  This will be updated to use an external PIO library.

* The CMEPS used in [UFS S2S model](https://github.com/ufs-community/ufs-s2s-model) is currently responsible to initialization of the PIO library. Since there are now two components (CMEPS and CDEPS) that require PIO in the HAFS model, this approach fails because the PIO initialization will be only valid for the mediator component (CMEPS). To fix the issue, the PIO initialization has been moved to the NEMS driver. In this way, multiple components can use PIO. The PIO initialization has been made optional in the mediator to support different UFS applications such as UFS S2S and HAFS. 

* The UFS Weather Model is designed to have the FV3atm model always active. The build system of the model is slightly modified not to build FV3 and FMS in case of using data atmosphere.

* The current implementation uses custom build ESMF library (8.1.0 b24), which can be accessed by following commands.

  ```
  module use /work/noaa/nems/tufuk/progs/modulefiles/esmfpkgs/intel/2018.4
  module load esmf-8.1.0b24_patched_nothreading-ncdfio-intelmpi-O
  ```
  This build adds the build flag `-DMUST_NOTUSE_MALLOC_TRIM` to avoid a hang with Intel on Orion.  A later snapshot of ESMF (8.1bs33) is expected to fix this issue.
  
## Steps to run the model (DATM+HYCOM)

```
# Get application
# The NOAA Gerrit access need to be setup previously 
git clone --recursive -b feature/hafs_cdeps https://github.com/uturuncoglu/HAFS.git

# Build the model (HYCOM+CMEPS+CDEPS)
# build_forecast.sh will call following command
# ./compile.sh "$FV3" "$target" "HYCOM=Y CMEPS=Y CDEPS=Y" 32bit YES NO
# $GROUP variable points to the group directory that user belongs such as nems
cd /work/noaa/$GROUP/$USER/HAFS/sorc
./build_forecast.sh

# Copy static run directory and extract it
cd /work/noaa/$GROUP/$USER/
cp /work/noaa/nems/tufuk/share/RUN_test.tar.gz .
tar -zxvf RUN_test_20201022.tar.gz

# Link model executable to run directory
cd RUN_test
ln -sf /work/noaa/$GROUP/$USER/HAFS/sorc/hafs_forecast.fd/tests/fv3_32bit.exe .

# Link module file
ln -sf /work/noaa/$GROUP/$USER/HAFS/sorc/hafs_forecast.fd/modulefiles/orion.intel/fv3 modules.fcst

# Edit datm_in and fix following paths according to new run directory
# 1) model_maskfile that points ERA5 ESMF mesh file
# 2) model_meshfile ERA5 ESMF mesh file

# Edit datm.streams.xml and fix following paths according to new run directory
# 1) stream_mesh_file that points ERA5 ESMF mesh file
# 2) stream_data_files that points ERA5 input

# Edit nems.configure and fix following paths according to new run directory
# 1) domain_atm and mesh_atm under ATM_attributes:: section
# 2) diro under ATM_modelio:: section 

# Edit job_card and change defined account if it is different from "nems"
# by default it is set as #SBATCH --account=nems

# Submit job
sbatch job_card
```

## Initial validation with ERA5 dataset

The initial results of sea surface temperature (SST) for HYCOM coupled with ERA5 data atmosphere can be seen in Fig. 1 (2019-09-02). In this case, the model results are compared with the available observations (OBS, [GHRSST](https://www.ghrsst.org)), a standalone HYCOM simulation forced with GFS v15 (GFS) and HYCOM coupled with the CDEPS data atmosphere using the ERA5 dataset (ERA). It can be seen that the ERA simulation is able to reproduce main spatial and temporal characteristics of both the observational data and the model forced with GFS v15 output.

|   |
|:-:|
| <img src="images/Fig_02_20190902.png"> |
| *Figure 1: Daily average sea surface temperature (SST) and time-series. The grey shaded area in the time series show the time period (2019-09-02) that is used to calculate daily average for spatial plot. The black box in the spatial plot indicates the sub-region that is used to calculate the time-series.* | 

## What is next?

* Configurations with data models need to be added to the regression test framework (_rt.sh_). This is currently in progress.

* For HYCOM, the model still reads forcings from static files and the NUOPC Connector overwrites these fields when run in the coupled mode. An option is needed to either read in all zeros, or replace fields with zeros in memory, in order to ensure that all fields are correctly overwritten by the NUOPC Connector in coupled mode.  (i.e., that offline forcings are not accidentally used)

* A configuration with active atmosphere and data ocean needs to be implemented. This requires adding a new data stream to CDEPS to allow forcing the active atmosphere with high-resolution (both temporal and spatial) ocean products. Candidates are:

	* [GHRSST](https://www.ghrsst.org) - 2002-ongoing (daily), ~5km
	* [NOAA High-Resolution Blenden Analysis of SST](https://climatedataguide.ucar.edu/climate-data/sst-data-noaa-high-resolution-025x025-blended-analysis-daily-sst-and-ice-oisstv2) - 1981-ongoing (daily), 0.25 deg.

* CDEPS needs to be improved to support temporally sub-setting data files. See GitHub issue [here](https://github.com/ESCOMP/CDEPS/issues/26).


