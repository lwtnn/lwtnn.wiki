Quick Start With Sequential API
-----------
The following instructions apply to the sequential API in Keras.

After running `make`, there are some required steps:

##### 1) Save your network output file
Make sure you saved your architecture and weights file and created your input variable
file. See [the lwtnn Keras Converter wiki page][weightsInputs] for the _correct_ procedure in doing all of this.

Then:
```
lwtnn/converters/keras2json.py architecture.json inputs.json weights.h5 > neural_net.json
```

##### 2) Test your saved output file
A good idea is to test your converted network.

If you have a sequential _feed-forward_ neural network do
```
./bin/lwtnn-test-arbitrary-net neural_net.json
```
If you have a sequential _recurrent_ neural network do
```
./bin/lwtnn-test-rnn neural_net.json
```
In both cases, a basic regression test is performed with a bunch of random
numbers. This test just ensures that lwtnn can in fact read your NN.

[weightsInputs]: https://github.com/lwtnn/lwtnn/wiki/Keras-Converter

##### 3) Apply your saved neural network within C++ code

```C++
Code snippet to be added soon.
```

After the constructor for the class `LightweightNeuralNetwork` is constructed,
it has one method, `compute`, which
takes a `map<string, double>` as an input and returns a `map` of named
outputs (of the same type). It's fine to give `compute` a map with
more arguments than the NN requires, but if some argument is _missing_
it will throw an `NNEvaluationException`.

All inputs and outputs are stored in `std::map`s to prevent bugs with
incorrectly ordered inputs and outputs. The strings used as keys in
the map are specified by the network configuration.
