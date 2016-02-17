General File Structure
----------------------

Julian's NNs required the following to be converted to JSON:

 - A directory with the weight and bias information, with files named according to `[wb]_l_*.npy` where the `w` or `b` is for weights or biases, and the `*` is the layer number.
 - A second "architecture" directory:
  + This should contain two preprocessing files, one for the mean (`mean.npy`) and one for the standard deviation (`std.npy`) of each input variable. These are used to scale and shift the data.
  + This should also contain a file called `arch.json`.

### The Architecture File ###

This should be formatted as follows:

```json
{
    "training_dataset": "delphes high-level flavor tagging features",
    "layers": [
        {"type": "dense", "activation": "rectified"},
        {"type": "dense", "activation": "rectified"},
        {"type": "dense", "activation": "rectified"},
        {"type": "dense", "activation": "rectified"},
        {"type": "dense", "activation": "rectified"},
        {"type": "dense", "activation": "rectified"},
        {"type": "dense", "activation": "rectified"},
        {"type": "dense", "activation": "rectified"},
        {"type": "dense", "activation": "rectified"},
        {"type": "dense", "activation": "softmax"}
    ],
    "inputs": [
        "pt", "eta",
        "track_2_d0_significance", "track_3_d0_significance",
        "track_2_z0_significance", "track_3_z0_significance",
        "n_tracks_over_d0_threshold",
        "jet_prob",
        "jet_width_eta",
        "jet_width_phi",
        "vertex_significance", "n_secondary_vertices",
        "n_secondary_vertex_tracks", "delta_r_vertex",
        "vertex_mass", "vertex_energy_fraction"],
    "outputs": ["light", "charm", "bottom"]
}
```