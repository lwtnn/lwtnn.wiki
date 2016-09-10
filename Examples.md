Within Athena
-------------

Unfortunately this code is obfuscated by the fact that we need to run multiple versions and handle lots of variables, but two examples of Athena code exist:

 - [DL1][dl1] uses `lwtnn` as a feed-forward network (search for `m_NeuralNetworks` or `compute`)
 - [IPRNN][rnn] uses `lwtnn` as an RNN (search for `reduce`)


[dl1]: https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/JetTagging/JetTagTools/trunk/src/DL1Tag.cxx
[rnn]: https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/JetTagging/JetTagTools/trunk/src/RNNIPTag.cxx

In this repo
------------

See `lwtnn-test-rnn.cxx` and `lwtnn-test-arbitrary-net.cxx`

In RootCore
-----------

We're working on an implementation...