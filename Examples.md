Within Athena and AnalysisBase `≥ 21.2.4`
-------------
`lwtnn` has now been included in releases `≥ 21.2.4` which include `Athena` as well as `AnalysisBase` type releases (i.e. `AnalysisTop`).

<details> 
<summary>AnalysisBaseExternals example</summary>

These are self contained examples using `lwtnn` in `AnalysisBaseExternal` type releases. Packages like `AnalysisTop` get built on top of this, and so extrapolating from these examples should be straight forward.

Go to the [Keras sequential model example](https://github.com/lwtnn/lwtnn-examples/tree/master/Sequential/AnalysisBase)

Go to the [Keras functional model example](https://github.com/lwtnn/lwtnn-examples/tree/master/Functional/AnalysisBase)

</details>

Within Athena `< 21.2.4`
-------------

Unfortunately this code is obfuscated by the fact that we need to run multiple versions and handle lots of variables, but two examples of Athena code exist:

 - [DL1][dl1] uses `lwtnn` as a feed-forward network (search for `m_NeuralNetworks` or `compute`)
 - [IPRNN][rnn] uses `lwtnn` as an RNN (search for `reduce`)


In this repo
------------

See `lwtnn-test-rnn.cxx` and `lwtnn-test-arbitrary-net.cxx`

In RootCore
-----------

 - [Boson tagging tool][boson] for W-tagging. Note that the `boost` directory in this repository isn't needed any more. It was previously needed because RootCore didn't have the `property_tree` json parser in earlier versions, but this has since been added.

  - [ttgamma][ttgamma] at 13 TeV. This makes use of AnalysisTop and the sequential keras models. There are 3 NN's being created in the EventSaver.

[boson]: https://gitlab.cern.ch/omajersk/JetSubstructureTools/tree/master/NNTaggingTools
[ttgamma]: https://gitlab.cern.ch/atlas-TtGammaRun2/AnalysisTop/blob/master/TtGamma/Root/TtGammaEventSaver.cxx#L56
[dl1]: https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/JetTagging/JetTagTools/trunk/src/DL1Tag.cxx
[rnn]: https://svnweb.cern.ch/trac/atlasoff/browser/PhysicsAnalysis/JetTagging/JetTagTools/trunk/src/RNNIPTag.cxx


On cvmfs (outside RootCore)
---------------------------

 - [All-Hadronic Top Quark Charge Asymmetry][AllHadAC] for discriminating between hadronically decaying top quarks and top antiquarks (reconstructed as large-R jets).  The `setup.sh` script links to the necessary Boost and Eigen headers/libraries with `lsetup` except for the `property_tree` (which is included in its own directory).  The neural network is built using Keras and loaded with lwtnn within c++ code to get the discriminant for each large-R jet.

[AllHadAC]: https://gitlab.cern.ch/AllHadAC/CyMiniAnaAC