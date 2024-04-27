# CESM-planets 2024-04-24

## Developer Notes

- CESM-Planets err'd out during the externals checkout phase due to GitHub's permanent removal of Subversion support on 2024-01-08. (Please see https://github.blog/2023-01-20-sunsetting-subversion-support/ for details.) We updated CESM-planets to the latest versions of CESM/CAM which fix the problem. 

### New Features - NA

### Bug Fixes/Parameter Tuning

- CESM-planets now successfully checks out all external repositories.

### Changed Config
- Updated just about all External component versions 


### Developers responsible for these fixes
John Truesdale (@jtruesdal)

***

# CESM-planets 2023-10-11

## Developer Notes

With this latest commit, the main branch of CESM-planets is a full featured version of CESM with framework updates to allow creation, build, and execution of a simple Mars simulation case. Mars specific configuration features have been integrated into the framework and now provide a consistent interface. Additionally, there is a new external pointing to a local copy of the UK Met SOCRATES radiation transfer library, the CESM interface code to build that library and a template for the interfacing SOCRATES with a Mars adapted version of CAM.

### New Features - CESM-planets
- Documentation!!!
> - [CESM Planets Wiki](https://github.com/NCAR/CESM-planets/wiki)
> - [Quick Start Guide](https://github.com/NCAR/CESM-planets/wiki/Quick-Start)
> - [Release Notes](https://github.com/NCAR/CESM-planets/wiki/Release-Notes)
- [Consistent interface to CESM framework](https://github.com/NCAR/CESM-planets/wiki/Quick-Start) for Mars specific configurations
- New Externals
> - The cam-mars branch of CAM is now included as and external for CESM-planets and automatically imported
> - [SOCRATES_interface ](https://github.com/ESCOMP/SOCRATES_interface) is a new external which includes new CESM routines to import, configure and build the SOCRATES library code.
> - New UK Met SOCRATES library external (For now the repository is private)
> - Filled out rest of CESM-planets externals with CESM externals that work with the current version of cam-mars.

### New Features - cam-mars
- New radiation.F90 socrates interface for cam-mars (template version only! currently being developed) 
- Mars defaults added to configure and build routines.
- New compsets
> - FMARSHS94 - Mars Held Suarez simple model configuration
> - FMARS - Development compset using SOCRATES radiation code
> - FMARSRRTMG - Development compset running Mars with RRTMG core (Useful for understanding CAM/rrtmg interface)

### Bug Fixes/Parameter Tuning

The default for `se_nsplit` which determines the spectral elements dynamic timestep was changed from 8 to 16, to make the model more stable when running from the default initial condition.  Many of the dycore parameters will continue to be tuned as development continues.

### Changed Config
- configure script 
> - new -mars option 
> > `-mars              setup for Mars simulation.`
> - new `socrates` option for choice of radiation library 
> > `-rad <name>        Specify the radiation package [rrtmg | camrt | socrates]`
- build-namelist script and associated xml files 
> - initial checks for mars and socrates configurations
> - includes new socrates library in the filepath arguments

The CAM-Mars branch of CAM received the majority of the changes for this update. The CAM configure script and associated xml files were updated to allow passing a -mars configuration flag which enables the CAM routines providing basic atmospheric state and conversions to work with Mars environmental characteristics. For now all Mars specific code is delineated in the CAM fortran files using the cpp directive `#ifdef planet_mars`.  In the future all routines involved with general planetary configuration with have their interfaces generalized and the Mars code explicitly integrated as a configuration option dependent on the planet being modeled. The -mars configure option will also be generalized to -planet [Earth|Mars|...].  The configuration script also has added `socrates` as an option to the -rad argument for choosing a radiation core. When `-rad socrates` and/or `-mars` is configured, the framework will compile the socrates external code for use as a library.

### Developers
Peter Lauritzen (@PeterHjortLauritzen)
Dan Marsh (@dan800)
John Truesdale (@jtruesdal)
Brian Medeiros (@brianpm)

