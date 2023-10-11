CESM-planets 2023-10-11

## Developer Notes

With this latest commit, the main branch of CESM-planets is a full featured version of CESM with framework updates to allow creation, build, and execution of a simple Mars simulation case. Mars specific configuration features have been integrated into the framework and now provide a consistent interface. Additionally, there is a new external pointing to a local copy of the UK Met SOCRATES radiation transfer library, the CESM interface code to build that library and a template for the interfacing SOCRATES with a Mars adapted version of CAM.

# New Features
- Documentation!!!
> - [CESM Planets Wiki](https://github.com/NCAR/CESM-planets/wiki)
> - [Quick Start Guide](https://github.com/NCAR/CESM-planets/wiki/Quick-Start)
> - [Release Notes](https://github.com/NCAR/CESM-planets/wiki/Release-Notes)
- New UK Met SOCRATES library external
> - For now the repository is private
- New CESM-planets interface to the SOCRATES RT library
> - Allows CESM-planets to import the SOCRATES code from an external source
> - CESM framework buildlib and Makefile support for linking with component models.

## :beetle: Bug Fixes

- description

## :wrench: Changed Config

- description

## :books: Docs

- description

## :link: Website

- description

## :building_construction: Build

- description

## :gear: Code

- description
## Developers
Peter Lauritzen (@PeterHjortLauritzen)
Dan Marsh (@dan800)
John Truesdale (@jtruesdal)
Brian Medeiros (@brianpm)

