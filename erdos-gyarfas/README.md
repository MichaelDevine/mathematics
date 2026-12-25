# A computer-assisted proof of the Erdős–Gyárfás conjecture through order 71

Michael Devine | mike@circumjovial.com | https://circumjovial.com

[Read the paper](Erdos-Gyarfas-through-71.pdf) · [Lean supplement](Erdos-Gyarfas-through-71-lean.zip) · [Zenodo](https://doi.org/10.5281/zenodo.25637305)

Every nonempty finite simple graph on at most 71 vertices with minimum degree
at least three contains a simple cycle of length 4, 8, 16, 32 or 64.
This covers both even and odd orders. The conjecture remains open in general.

## Check the proof

The [certificate directory](certificate/) has the downloads, SHA-256 digests
and replay instructions for this edition. The independent reader accepted
all 1,707 ordinary search trees, covering 25,455,746,545 decisions.
The separate two-defect calculation and supporting checks are included.

The Lean sources formalize the transfer theorem and selected mathematical
arguments. The concrete pruning proofs and finite checks are external to Lean.

[Previous edition through 65](https://github.com/MichaelDevine/mathematics/tree/EG-65/erdos-gyarfas)
