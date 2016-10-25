### Testing Your NN ###

If you've trained with Keras, there should be a script, `converters/keras2json.py` which converts the Keras to JSON. This can be fed into `./bin/lwtnn-test-rnn` (for RNNs) or `./bin/lwtnn-test-arbitrary-net` (for feed-forward nets). 

The output from these routines can be checked against the results from Keras:
 - In the feed forward case, the inputs are equivalent to giving Keras a single vector, `np.linspace(-1, 1, n_features)`.
 - In the RNN case, the inputs are equivalent to `np.linspace(-1, 1, 20)[:,None] * np.linspace(-1, 1, n_features)`.

#### Testing a Feed-Forward Net with an Arbitrary Pattern ####

You can give `lwtnn-test-arbitrary-net` three arguments instead of the normal one.

In this case you'll call

```
lwtnn-test-arbitrary-net nn-config.json labels.txt values.txt
```

The test program expects both `labels.txt` and `values.txt` to be whitespace separated, with one column for each network input value. The `labels.txt` file exists to establish the ordering of the variables contained in `values.txt` and should contain exactly one line. The `values.txt` file can contain an arbitrary number of lines, each will be evaluated in sequence.

For example, if a given NN expects the inputs `x`, `y`, and `z`, these two files may be defined as follows:

`labels.txt`:
```
x y z
```
`values.txt`:
```
1 2 3
4 5 6
```

In this case, the first set of inputs to the network will be `x = 1`, `y = 2`, `z = 3`, while the second set will be `x = 4`, `y = 5`, `z = 6`.