# The Erdős–Gyárfás conjecture for graphs of treewidth at most five

Michael Devine | mike@circumjovial.com | https://circumjovial.com

[Paper (PDF)](erdos-gyarfas-treewidth-five.pdf) · [Download the certificate (ZIP)](erdos-gyarfas-treewidth-five-certificate.zip?raw=1) · [Zenodo record](https://doi.org/10.5281/zenodo.25435344)

Every nonempty finite simple graph of minimum degree at least three and treewidth at most five contains a simple cycle of length **4, 8, 16 or 32**, regardless of the number of vertices. The bound 32 is sharp. Section 6 gives a cubic graph on 138 vertices of treewidth at most four with a 32-cycle and no 4-, 8- or 16-cycle.

## Replay the proof

Sections 2–5 reduce the upper bound to a finite calculation on 439,903 records. The ZIP contains the table, verification programs, file digests, reference output and instructions. Extract the archive and run the following commands from the directory containing `sides.txt` on Linux with GCC and Python 3.

```sh
set -eu
g++ -O3 -std=c++17 -fopenmp check.cpp -o check
g++ -O2 -std=c++17 -fopenmp controls.cpp -o controls
./controls
./check sides.txt
python3 sharpness.py
```

All three programs must finish successfully. The controls print `PASS local controls`. The main verifier must cover the full range and report

```text
PASS [0,439903) anchors 439903 star 16 proposals 4750221 legal 5369280 forget 6256894
```

The Python program checks the building block and the 138-vertex construction. See the archive's `README.md` and `replay.txt` for details.

## SHA-256 checksums

```text
61e06de88d5b4cc7999dbe9bddfdc3f39c0d9bfadd40caf716a4473b68bc82fd  erdos-gyarfas-treewidth-five.pdf
18e94db3b45eb1f70ea2daee09acd8183cdbb7ba5bbf020b5cdb07b6c9c1152f  erdos-gyarfas-treewidth-five-certificate.zip
```
