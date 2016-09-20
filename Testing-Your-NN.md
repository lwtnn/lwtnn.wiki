### Testing Your NN ###

If you've trained with Keras, there should be a script, `converters/keras2json.py` which converts the Keras to JSON. This can be fed into `./bin/lwtnn-test-rnn` (for RNNs) or `./bin/lwtnn-test-arbitrary-net` (for feed-forward nets). 

The output from these routines can be checked against the results from Keras:
 - In the feed forward case, the inputs are equivalent to giving Keras a single vector, `np.linspace(-1, 1, n_features)`.
 - In the RNN case, the inputs are equivalent to `np.linspace(-1, 1, 20)[:,None] * np.linspace(-1, 1, n_features)`.