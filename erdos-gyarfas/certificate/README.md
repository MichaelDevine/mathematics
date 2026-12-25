# Order-71 certificate

Michael Devine | mike@circumjovial.com | https://circumjovial.com

[Paper and Lean](../) · [All release assets](https://github.com/MichaelDevine/mathematics/releases/tag/EG-71) · [Part checksums](SHA256SUMS) · [Ordinary replay report](bound71.json)

The 17 numbered parts are consecutive slices of **one ZIP64 archive**.
Download every part to the same empty folder. Keep the filenames unchanged.
GitHub's automatic source archives do not include the numbered parts.

| Download | Bytes |
| --- | ---: |
| [001](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.001) | 1,073,741,824 |
| [002](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.002) | 1,073,741,824 |
| [003](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.003) | 1,073,741,824 |
| [004](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.004) | 1,073,741,824 |
| [005](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.005) | 1,073,741,824 |
| [006](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.006) | 1,073,741,824 |
| [007](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.007) | 1,073,741,824 |
| [008](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.008) | 1,073,741,824 |
| [009](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.009) | 1,073,741,824 |
| [010](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.010) | 1,073,741,824 |
| [011](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.011) | 1,073,741,824 |
| [012](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.012) | 1,073,741,824 |
| [013](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.013) | 1,073,741,824 |
| [014](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.014) | 1,073,741,824 |
| [015](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.015) | 1,073,741,824 |
| [016](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.016) | 1,073,741,824 |
| [017](https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.017) | 186,301,809 |

## Download and combine

With curl, the bracketed range downloads every part. Repeat the command
to resume interrupted downloads. On Windows use `curl.exe`.

```sh
curl -fL --retry 5 -C - -O "https://github.com/MichaelDevine/mathematics/releases/download/EG-71/Erdos-Gyarfas-through-71-certificate.zip.[001-017]"
```

On Windows, choose `Erdos-Gyarfas-through-71-certificate.zip.001` in 7-Zip File Manager and use **Combine files**.
In PowerShell use `Get-FileHash Erdos-Gyarfas-through-71-certificate.zip -Algorithm SHA256`.
On Linux use the following commands. On macOS substitute `shasum -a 256`
for `sha256sum`.

```sh
cat Erdos-Gyarfas-through-71-certificate.zip.[0-9][0-9][0-9] > Erdos-Gyarfas-through-71-certificate.zip
sha256sum Erdos-Gyarfas-through-71-certificate.zip
```

The joined file must have **17,366,170,993 bytes** and SHA-256

```text
2d123beeb5e3137875732bdfece0781d1b8ea9d33df287008330570ca19cf23f
```

## Verify

Extract the joined archive with a ZIP64-capable utility. Allow at least
26 GB for extraction in addition to the archive and any parts you keep.
Follow `CERTIFICATE.md` in the extracted directory. It covers building
the seven C++ readers and starting the full replay. A quick integrity
check is available with `python3 -B replay.py --data-only`. This checks
the data without establishing the mathematical conclusion.

The SHA-256 of `PUBLIC_MANIFEST.json` inside the ZIP is
`cbe344590f701a7e353b2c3d06746e289f6de95a8d8d94e526cfdac60a09ee28`. The digest of `bound71.json` is
`15cf434d1b5f9f55e74b844011bf877fecb7a626155c1fd0185dcecfed9fbf61`, as printed in the paper.
