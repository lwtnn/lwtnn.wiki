I've setup a virtual environment that should have everything you need to run on `gpatlas`.

Quick Start
-----------

 1. Open a clean session
 2. run `> source /home/dguest/public/lwtnn-gpatlas/setup-and-build.sh`

You should see a few lines printed out, with ` *** Success! *** ` somewhere in the middle if everything works.

More Details
------------

Internally this script checks out `lwtnn`, compiles, and then sets up a virtual environment for the required python packages.

### The Virtual Environment ###

To set up the virtual environment, run the following: 

    > source /home/dguest/public/venv/lwtnn/bin/activate