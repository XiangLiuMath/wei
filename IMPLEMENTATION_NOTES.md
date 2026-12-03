# TML-BP implementation notes

This distribution provides the archived TML-BP 411-feature workflow with explicit repairs and a local five-model inference interface. The model weights are hosted separately in `Models/`; they are not included in the program archive.

## Feature implementation

The archived cross-element barcode producer and consumer used different filenames. The reverse distance-matrix assignment also used an incorrect index. Both issues are repaired. Four-decimal barcode quantization, filtering thresholds, bin boundaries, and feature order are retained. Alpha values retain GUDHI's squared-radius convention; FRI Rips barcode endpoints are divided by two to match the official DIPHA radius convention.

On the 1STP example, the portable implementation and a Python-3 port of the repaired archived scripts differ by at most 5.684341886080802e-14 in their feature vectors. The supplied model 1 gives the same prediction with both vectors. Independent comparison with official DIPHA agrees exactly for finite FRI barcodes in dimensions 0, 1 and 2 after scale alignment.

These comparisons concern the repaired archived scripts. Independent agreement with the training-time feature pipeline has not been confirmed. No claim is made here to reproduce the paper's full benchmark results.

## Model interface and evidence

The original Predict.py reads five model files and reports their median with a kcal/mol label. The distributed program follows that rule. It reads the original protocol-0 gradient-boosted-tree layout represented by the supplied model 1, extracting numeric parameters without executing pickle callables. No model is retrained. A local numeric cache is generated automatically.

At the maintainer's request, models 2–5 are assumed to be valid and in the same format. Those files were not provided or tested during packaging. This assumption does not constitute a numerical validation of their predictions. No extra approval or confirmation step is imposed on users.

The previous model-1 example value (-10.172165248475707) is a computed installation check, not experimental ground truth and not the five-model median. The MOL2 example is a geometry-only export of the deposited ligand coordinates, without assigned bond orders.

Publication: https://doi.org/10.1002/cnm.2914
