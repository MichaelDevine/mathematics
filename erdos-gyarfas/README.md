# A computer-assisted proof of the Erdős–Gyárfás conjecture through order 60

Michael Devine | mike@circumjovial.com | https://circumjovial.com

[Paper](Erdos-Gyarfas-through-60.pdf) · [Lean sources](Erdos-Gyarfas-through-60-lean.zip) · [Zenodo record](https://doi.org/10.5281/zenodo.25365870)

Every nonempty finite simple graph on at most 60 vertices with minimum degree at least three contains a simple cycle of length 4, 8, 16 or 32. The proof is computer-assisted. The general conjecture remains open.

## Recover the certificate

Download all 32 numbered parts, from `.zip.001` through `.zip.032`, into the same folder. They are consecutive bytes of **one ZIP file**. Keep the original filenames. The paper and Lean ZIP are separate downloads.

On Windows, open `Erdos-Gyarfas-through-60-certificate.zip.001` in 7-Zip with all parts present. Use **Combine files** in 7-Zip File Manager to restore the original ZIP, or extract the contents directly.

On Linux or macOS, run the following command from this folder.

```sh
cat Erdos-Gyarfas-through-60-certificate.zip.0[0-9][0-9] > Erdos-Gyarfas-through-60-certificate.zip
```

The complete ZIP is **2,741,550,182 bytes**. Its SHA-256 digest is

```text
ad71ea37073ff6d4437c16c876e82cab71ef11012954da69404f5e8c68edcb90
```

Extract the ZIP onto a filesystem supporting individual files larger than 4 GiB. Allow at least 5.1 GB for the extracted contents in addition to the archive.

## Replay the proof

Follow `CERTIFICATE.md` inside the certificate to build the two C++ readers and run the Python driver on 64-bit Linux. Full replay reconstructs all required branches across 194 auxiliary trees and 1,162 ordinary trees. Checking a digest only verifies file integrity.

The Lean supplement formalizes the hand reductions under the hypotheses listed in its README. The computational verification uses the native readers.
