# TDL-MP implementation notes

## Source and inference contract

Recovered original scripts from the provided TDL.zip archive. The archived Predict.py normalizes a topology tensor of shape (48,45) and an auxiliary vector of length 482, reads MP_model_AlphaNoCut_1.h5 through MP_model_AlphaNoCut_15.h5, and reports their arithmetic mean with a kcal/mol label. Its duplicate Models/Models/ path is corrected to one flat Models/ directory. Four original normalization arrays are also required there.

## Feature fidelity and explicit changes

The archived protein.py is retained byte for byte. Its alpha selector compares the integer residue ID with the string H, so prepared hydrogen atoms enter the alpha point set. This historical behavior is preserved, rather than silently replaced by a heavy-atom selection. Pairwise C/N/O features retain their element selection. Alpha filtration values retain GUDHI squared radii. No unverified square-root rescaling is introduced.

MutationFeature.py retains the original ordering and 0.25 bins up to 12.0. Binary NPY output is opened in binary mode. Exact distance/birth values of 12.0 are assigned to the final bin to fix the original out-of-bounds index; the original code already included that endpoint in its cutoff. This boundary repair does not change the tested 1PGA feature tensor.

Protein preparation follows the archived force-field choices: wild type AMBER, mutant CHARMM, MIBPB grid spacing 0.5. Chain extraction uses the independently implemented canonical PDB selector previously checked in the TML-MP preparation port. VMD is not distributed. The TDL feature generator is distinct from the TML-MP 1226-vector pipeline.

## Legacy neural runtime

The original launcher names Keras 1.1.2 and Theano but does not record the Theano version. This bundle uses Keras 1.1.2 and tested Theano 0.8.2 with Python 3.9.25, NumPy 1.21.6, SciPy 1.7.3, GUDHI 3.4.1.post1 and h5py 3.8.0. CPU FAST_COMPILE mode disables C compilation. Legacy HDF5 byte/string attributes are handled without changing model parameters. Inference loads architecture and weights without restoring training optimizer state.

Only built-in supported layer classes are loaded. Serialized Lambda and unknown custom classes are rejected. Actual H5 files were not supplied, so their compatibility is assumed to follow the original interface, not claimed as measured. Independent agreement with the training-time feature data and paper benchmarks has not been established.

## Validation limits

The 1PGA A:G9A pH7 feature workflow produced finite (48,45) and (482,) inputs. Its auxiliary vector agrees exactly with the previously validated shared molecular preparation. Synthetic full H5 networks tested convolution, ReLU, pooling, flatten, inference dropout, dense branches, concatenation, normalization and 15-output mean against independent NumPy calculations. These are software checks, not experimental stability predictions or tests of the missing trained ensemble. Test weights and normalization files are excluded from both release Models/ directories.

Publication: https://doi.org/10.1371/journal.pcbi.1005690
