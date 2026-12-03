# TDL-BP implementation notes

## Input and inference contract

The original Get_structure.py selects supported protein heavy atoms within 50 Angstrom of ligand heavy atoms. PrepareData.py forms a 200-by-72 array: 36 atom-pair distance-count channels, 18 carbon-only alpha channels, and 18 all-supported-heavy-atom alpha channels. Protein, complex and complex-minus-protein summaries retain the original column order. The unused cumulative pair-count array is not substituted for the original distance counts.

Atom-pair distance bins have width 0.25 Angstrom. Alpha filtration values preserve the original GUDHI squared-radius convention, with numerical bins of 0.25 through 50.0; they are not silently square-rooted. Alpha bars shorter than 0.1 are excluded by the original producer. Exact accepted endpoints of 50.0 are assigned to the last bin to repair the original out-of-bounds index. This changes no entries in the tested 1STP example.

The original Predict.py loads 15 JSON architecture/H5 weight pairs, normalizes the tensor with X_mean_all.npy and X_std_all.npy, averages the network outputs and multiplies by -1.3633 to report kcal/mol. The wrapper preserves that numeric formula and output dtype behavior. Raw network scores are recorded without claiming independently recovered training-label provenance.

## Bundled normalization data

The two original normalizers were present in the provided TDL.zip source archive. They are copied unchanged to normalization/ in the program, leaving Models/ empty for the 30 user-supplied model files. Their shapes are (200,72), all entries are finite, and standard deviations are positive. These are original training statistics, not values estimated from the installation example. If using a different model ensemble, its matching normalizers must be supplied explicitly with --normalization-dir.

## Runtime and compatibility

Uses the Keras 1.1.2/Theano 0.8.2 runtime tested for this package, with Python 3.9.25, NumPy 1.21.6, SciPy 1.7.3, GUDHI 3.4.1.post1 and h5py 3.8.0. The BP launch script does not establish exact original neural-library versions; compatibility of the unprovided JSON/H5 files is assumed to follow this legacy interface, not claimed as tested.

CPU execution does not require a compiler or GPU. The old Theano Python implementation cannot directly execute half padding. An explicit symmetric-zero-padding plus valid-convolution fallback preserves Theano same-padding semantics, followed by the original cropping. Odd and even kernels were checked against independent NumPy computations. Weights are not modified or retrained. Unknown custom layers and executable Lambda configurations are rejected.

MOL2 atoms are read by fields instead of fragile fixed columns. Supported atom selection and coordinates were checked against the original fixed-column parser on the example. Multiple protein models, unresolved alternate conformers, duplicate atoms, unsupported ligand elements and invalid numeric input produce explicit errors. No docking or pose alignment is performed.

## Validation limits

The real 1STP structure gives a finite (200,72) tensor exactly equal to a Python-3 I/O port of the archived feature scripts. Separate synthetic JSON/H5 pairs checked normalization, CNN execution, 15-output mean and -1.3633 conversion against NumPy. No scientific pretrained JSON/H5 files were provided, loaded or verified. Synthetic models are not distributed. These software checks do not reproduce paper benchmark performance or independently validate training-time feature/model agreement.

Publication: https://doi.org/10.1371/journal.pcbi.1005690
