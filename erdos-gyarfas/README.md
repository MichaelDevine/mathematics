# A computer-assisted proof of the Erdős–Gyárfás conjecture through order 64

Michael Devine | mike@circumjovial.com | https://circumjovial.com

[Read the paper](Erdos-Gyarfas-through-64.pdf) · [Download the Lean supplement](Erdos-Gyarfas-through-64-lean.zip) · [Zenodo DOI 10.5281/zenodo.25368473](https://doi.org/10.5281/zenodo.25368473)

Every nonempty finite simple graph with at most 64 vertices and minimum degree at least three contains a simple cycle of length 4, 8, 16, 32 or 64. The argument covers all smaller orders. The conjecture for arbitrary order remains open in this work.

## Get the certificate

The 312 numbered files from `.zip.001` through `.zip.312` are consecutive pieces of **one ZIP archive**. Download all of them into a new folder. The paper and the Lean archive are separate.

To download every part from a terminal, use the following command in that folder. The brackets are part of the URL pattern. On Windows use `curl.exe` in place of `curl`. Running the same command again resumes partial downloads.

```sh
curl -fL --retry 5 -C - -O "https://raw.githubusercontent.com/MichaelDevine/mathematics/main/erdos-gyarfas/Erdos-Gyarfas-through-64-certificate.zip.[001-312]"
```

On Windows, select `Erdos-Gyarfas-through-64-certificate.zip.001` in 7-Zip File Manager and use **Combine files**. On Linux or macOS, run the following command.

```sh
cat Erdos-Gyarfas-through-64-certificate.zip.[0-9][0-9][0-9] > Erdos-Gyarfas-through-64-certificate.zip
```

The combined ZIP contains **10,452,747,976 bytes**. Its SHA-256 digest is

```text
69f96afd7bb488559f40783f6683f99f92e26783ebc2a939593ff40b931a0736
```

Check the combined file with `Get-FileHash` in PowerShell, `sha256sum` on Linux or `shasum -a 256` on macOS. Extract on a filesystem that supports files larger than 4 GiB. Allow at least 20 GB for extraction in addition to the parts and combined archive.

## Verify the proof

From the extracted folder on 64-bit Linux, follow `CERTIFICATE.md`. The full check uses two C++17 readers and the Python standard library.

```sh
g++ -O3 -std=c++17 check_ordinary_base.cpp -o check_base
g++ -O3 -std=c++17 check_ordinary_bound.cpp -o check_bound
python3 replay.py 64
```

Full replay reconstructs the branches of 194 auxiliary trees and 1,342 ordinary trees. A matching file digest checks only the integrity of the download.

The Lean supplement proves the mathematical reductions under the stated hypotheses. The finite search and its verification are external to Lean. The supplement README gives the build instructions and the precise scope of the formal proofs.
