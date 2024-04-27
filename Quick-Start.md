# Quick Start to running CAM-Mars Held_Suarez-like simulation on NCAR supported machines.


## Download CESM-planets repository
    git clone --branch planets_dev https://github.com/NCAR/CESM-planets.git


## Checkout all externals including cam-mars atmosphere component of CESM-planets

    cd CESM-planets
    ./manage_externals/checkout_externals

## Create a Held-Suarez Mars case
A simple session to configure, build and run a Mars case for 1 day is illustrated as follows

    cd cime/scripts
    ./create_newcase --case test_Mars --compset FMARSHS94  --res ne16_ne16_mg17 --compiler intel --run-unsupported
    cd test_Mars
    ./xmlchange STOP_N=1,STOP_OPTION=ndays
    ./case.setup
    ./case.build
    ./case.submit


Using the –case, –compset, and –res parameters of create_newcase we have specified that our case will be named test_Mars, it will be set up to run a Simple Held_Suarez like forcing case, and CAM will use the Spectral Element dynamical core at a 2-degree resolution. A new directory called test_Mars is created and contains the files and utilities to fine-tune the CAM configuration and run the experiment. For this example, we will allow the model to use the default configuration settings and simply call case.setup, case.build, and case.submit to finalize the case, build the executable, and run the model.

A summary description of the setup/build/submit process can be found at the [CESM Quick Start](http://esmci.github.io/cime/versions/cesm2.2/html/users_guide/running-a-case.html)

Further, detailed information for each of the above steps can be found at:

* [create_newcase](http://esmci.github.io/cime/versions/cesm2.2/html/users_guide/create-a-case.html)
* [case.setup](http://esmci.github.io/cime/versions/cesm2.2/html/users_guide/setting-up-a-case.html)
* [case.build](http://esmci.github.io/cime/versions/cesm2.2/html/users_guide/building-a-case.html)
* [case.submit](http://esmci.github.io/cime/versions/cesm2.2/html/users_guide/running-a-case.html)

Users are encouraged to review these sections of the CIME user’s guide as they fully describe the CIME case control system used to configure and run CAM.
