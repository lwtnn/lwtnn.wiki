Supported Layers and Architectures
==================================

Neural networks (especially in high energy physics) are a quickly evolving field. As such we don't aim to support every possible layer that you might have seen. The bleeding-edge list of implemented layers is best checked by looking at the [list of enums in the configuration object][cppconfig], but we'll do our best to maintain a list here too.

Supported Topologies
--------------------

Currently we support simple feed-forward networks, and recurrent layers followed by a feed-forward network as implemented in the Keras "sequential" API. 

#### May be supported soon: ####

Please let us know if these would be useful to you, it may prompt us to implement it sooner!

 - Merging layers
 - Keras functional API with arbitrary graphs (longer term project)

Supported Feed-Forward Layers
-----------------------------

 - Dense Layers
 - "Batch" Normalization (we don't do training or support batch processing, so this is a constant offset and scale)
 - Maxout Dense Layers
 - Highway

Supported Recurrent Layers
--------------------------

 - LSTM
 - GRU
 - Embedding (sort of, implemented as a bit of a hack with merge some merging layers)

[cppconfig]: https://github.com/lwtnn/lwtnn/blob/master/include/lwtnn/NNLayerConfig.hh#L16-L19