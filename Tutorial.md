# Tutorial
This tutorial demonstrates a full example from training a NN (outside of LWTNN) to using LWTNN to rebuild and evaluate said trained NN. 
It is split into two parts **External to LWTNN** and **LWTNN** with evaluation done in both sections to validate each other.

## External to LWTNN
### Installing [Keras](https://keras.io/)
#### In a normal scenario:
    sudo python setup.py install
    sudo pip install keras h5py

By default this installs [Theano](http://deeplearning.net/software/theano/) as a backend. For the purpose of this tutorial, this is enough.
#### In lxpus:
Things are a little more tricky. Instructions to do this can be found on the [ATLAS Machine Learning Forum](https://twiki.cern.ch/twiki/bin/view/AtlasComputing/MLSoftwareStandAloneSetup#Conda_Based_Setup)

 OR

Install a local version of python3 in your home folder: 

    wget https://www.python.org/ftp/python/3.5.2/Python-3.5.2.tar.xz
    tar -xvf Python-3.5.2.tar.xz
    cd Python-3.5.2
    ./configure --enabled-shared --prefix=<path>/python_install
    make install
    export PATH=<path to python_install>/bin:$PATH
    export PYTHONPATH=<path to python_install>
    export LD_LIBRARY_PATH=<path to python install>/lib
    pip3 install keras h5py
  
For both methods on lxplus create `~.theanorc` with

    [global]
    device = cpu
    floatX = float32
    force_device=True
    [gcc]
    cxxflags=-march=corei7

### Training
### Evaluation

## LWTNN
### Evaluation 