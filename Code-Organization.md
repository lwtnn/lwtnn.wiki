A Quick Unit Test
-----------

After running `make`, to execute a unit test, just run `./tests/test-ipmp.sh`.
If nothing
goes wrong you should see something like:

```
all outputs within thresholds!
 *** Success! ***
cleaning up
```

[h5py]: http://docs.h5py.org/en/latest/build.html#source-installation-on-linux-and-os-x

#### Cool, what the hell did that do? ####

Take a look inside the test script, it does a few things:

 - Runs `./converters/keras2json.py`. This takes a [Keras][kr]
   output and write a JSON file to standard out.
 - Sends the output to `./bin/lwtag-test-rnn`. This will
   construct a NN from the resulting JSON and run a single test
   pattern.

Of course this isn't very useful, to do more you have to understand...



Code Organization
-----------------

Code is organized into a low and high level interface. The main files are:

 - `Stack` and `Graph` files: contain the low level NN classes, and
   any code that relies on Eigen.
 - `LightweightNeuralNetwork` and `LightweightGraph` files: contain
   the high-level wrappers, which implement STL (rather than Eigen)
   interfaces. To speed up compilation the header file can be included
   without including Eigen.
 - `NNLayerConfig` and `lightweight_network_config` headers: define
   the structures to initialize the (low and high level) networks.
 - `parse_json` files: contain functions to build the config
   structures from JSON.

There are a few other less important files that contain debugging code
and utilities.


#### The Low Level Interface ####

The `Stack` class is initialized with two parameters: the number of
input parameters, and a `std::vector<LayerConfig>` to specify the
layers. Each `LayerConfig` structure contains:

 - A vector of `weights`. This can be zero-length, in which case no
   matrix is inserted (but the bias and activation layers are).
 - A `bias` vector. Again, it can be zero length for no bias in this
   layer.
 - An `activation` function. Defaults to `LINEAR` (i.e. no activation
   function).

Note that the dimensions of the matrices aren't specified after the
`n_inputs` in the `Stack` constructor, because this should be
constrained by the dimensions of the `weight` vectors. If something
doesn't make sense the constructor should throw an
`NNConfigurationException`.

The `Stack::compute(VectorXd)` method will return a `VectorXd` of
outputs.

Testing an Arbitrary NN
-----------------------

The `lwtnn-test-arbitrary-net` executable takes in a JSON file along
with two text files, one to specify the variable names and another to
give the input values. Run with no arguments to get help.

You can also use `lwtnn-test-keras-arbitrary-net.py` to test the
corresponding model saved in the Keras format.

Recurrent Networks
------------------

Currently we support LSTMs and GRUs in sequential models. The low
level interface is implemented as `RecurrentStack`. See
`lwtnn-test-rnn` for a working example.

Again, the corresponding model in Keras can be tested with
`lwtnn-test-keras-rnn.py`.

Graphs
------

Like the feed-forward models, the graphs (functional models in Keras)
are broken into low level and high level interfaces. See
`lwtnn-test-graph.cxx` and `lwtnn-test-lightweight-graph.cxx` for a
working example.