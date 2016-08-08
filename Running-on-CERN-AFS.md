I've setup a virtual environment that should have everything you need to run on AFS.

Quick Start
-----------

 1. Open a clean session on `lxplus`
 2. run `> source /afs/cern.ch/user/a/atlasml/public/lwtnn/setup-and-build.sh`

You should see a few lines printed out, with ` *** Success! *** ` somewhere in the middle if everything works.

More Details
------------

Internally this script checks out `lwtnn`, compiles, and then sets up a virtual environment for the required python packages.

### The Virtual Environment ###

To set up the virtual environment, run the following: 

    > source /afs/cern.ch/user/a/atlasml/public/venv/lwtnn/bin/activate

this should set up a virtual environment with the right version of python and the libraries you need to run the `lwtnn` converters. To leave the virtual environment just run type `deactivate`.

Once you've activated the virtual environment, you can run the tests in `lwtnn/tests`.

### Testing Your NN ###

If you've trained with Keras, there should be a script, `converters/keras2json.py` which converts the Keras to JSON. This can be fed into `./bin/lwtnn-test-rnn` (for RNNs) or `./bin/lwtnn-test-arbitrary-net` (for feed-forward nets). 

The output from these routines can be checked against the results from Keras:
 - In the feed forward case, the inputs are equivalent to giving Keras a single vector, `np.linspace(-1, 1, n_features)`.
 - In the RNN case, the inputs are equivalent to `np.linspace(-1, 1, 20)[:,None] * np.linspace(-1, 1, n_features)`.