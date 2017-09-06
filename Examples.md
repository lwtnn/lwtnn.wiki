Within Athena and AnalysisBase `≥ 21.2.4`
-------------
`lwtnn` has now been included in releases `≥ 21.2.4` which include `Athena` as well as `AnalysisBase` type releases (i.e. `AnalysisTop`).

<details> 
<summary>AnalysisBaseExternals example</summary>

This shows a very basic, self contained example on using `lwtnn` in `AnalysisBaseExternal` type releases. Packages like `AnalysisTop` get built on top of this, and so extrapolating from this example to those should be straight forward.

First setup the required relase:

```
mkdir lwtnn_test ; cd lwtnn_test
asetup AnalysisBaseExternals,21.2.4,here
```

Overwrite the `CMakeLists.txt` so that it looks like this:

```cmake
cmake_minimum_required( VERSION 3.2 )
# Your project name
project( LwtnnTest )
# Tell cmake you want to find AnalysisBase external packages
find_package( AnalysisBaseExternals REQUIRED )
# NB: You can now use the find_package for lwtnn
find_package( lwtnn REQUIRED )

# Define some code that uses lwtnn
add_executable( testExec testExec.cxx )
# Find headers of and link libraries of lwtnn
target_include_directories( testExec PRIVATE ${LWTNN_INCLUDE_DIRS} )
target_link_libraries( testExec ${LWTNN_LIBRARIES} )
```

Now download `testExec.cxx` and `test_NN.json` and place them in `./lwtnn_test`. Then,

```
mkdir build; cd build
cmake ../
make
./testExec
```

should output

```
NN output = 0.524292
```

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