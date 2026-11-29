<h1 align="center">pvac-hfhe benchmarks</h1>
<p align="center">
  <img src="https://img.shields.io/badge/linux-AMD%20EPYC%208024P-blue?style=flat-square">
  <img src="https://img.shields.io/badge/mac-Apple%20M4%20Pro-blue?style=flat-square">
  <img src="https://img.shields.io/badge/License-GPL-green?style=flat-square">
</p>
<hr/>

a rerun of the pvac_hfhe_cpp benchmark suite on two machines, a linux server and a mac laptop. every scheme runs the same programs on the same machine, every output is decrypted and checked against an independent oracle, and tfhe is measured with real tfhe-rs integer operations instead of a gate count estimate. the linux run also covers 63 bit integers and full 127 bit field elements

compared: pvac_hfhe (research poc at [octra-labs/pvac_hfhe_cpp@071b0e9](https://github.com/octra-labs/pvac_hfhe_cpp/tree/071b0e909c119de815e284b347c4bd979cb59ef3), unoptimized, single threaded) against BFV, BGV and CKKS from OpenFHE 1.6.1 and real integers from tfhe-rs 1.8.2

- full linux tables: [benchmarks/README.md](benchmarks/README.md)
- method, every program, the mac run and how to check the numbers: [benchmarks/METHOD.md](benchmarks/METHOD.md)
- raw data: [benchmarks/results](benchmarks/results) (linux) and [benchmarks/results/macos](benchmarks/results/macos) (mac)

## linux

AMD EPYC 8024P, 8 cores / 16 threads, avx-512, bare metal, 64GB, Ubuntu 24.04, g++ 13.3.0, rustc 1.99.1, run of 2026-11-18 and 2026-11-19, two full passes. medians in ms, one worker

| program | PVAC_HFHE | BGV | BFV | CKKS | TFHE-rs |
|---|---|---|---|---|---|
| mul | 2.63 | 2.11 | 16.1 | 7.31 | 1870 (16 bit) |
| 63 bit mul | 2.72 | 2.11 | 16.1 | - | 59300 |
| 127 bit field mul | 2.72 | 2.11 | 16.0 | - | 236000 |
| ladder d1, rlwe set for depth 4 | 2.74 | 12.0 | 24.7 | - | 15500 |
| ladder d2, rlwe set for depth 4 | 13.0 | 24.4 | 49.2 | - | 47900 |
| ladder d4 | 143 | 41.2 | 98.7 | - | 147000 |
| polynomial | 12.7 | 15.1 | 35.5 | 16.9 | 4910 (16 bit) |
| dot product of 64 | 172 | 14.1 | 44.8 | 28.3 | 126000 (16 bit) |

## mac

Apple M4 Pro laptop, macOS 27.2, Apple clang 21.0.0, run of 2026-11-16, small programs only. medians in ms, one worker

| program | PVAC_HFHE | BGV | BFV | CKKS | TFHE-rs 16 bit |
|---|---|---|---|---|---|
| add | 0.00409 | 0.00275 | 0.00518 | 0.00522 | 221 |
| mul | 1.23 | 0.811 | 7.38 | 3.25 | 1520 |
| 64 independent products | 1.79 | 0.814 | 7.38 | 3.26 | 98500 |
| dot product of 64 | 84.0 | 5.79 | 20.5 | 13.6 | 103000 |
| polynomial | 5.85 | 7.00 | 16.5 | 7.37 | 4000 |
| chain d2 | 5.90 | 6.07 | 14.8 | 7.25 | 3050 |
| chain d4 | 67.1 | 19.4 | 45.2 | 19.4 | 6090 |

the order of the schemes on scalar multiplication is the same on both machines. do not divide a laptop number by a server number

## what it shows

- pvac_hfhe multiplication does not slow down with width, 2.63 ms on small values and 2.72 ms on full 127 bit field elements
- it is 6.10x faster than BFV and 2.78x faster than CKKS on one multiplication, and within 1.25x of BGV
- against rlwe configured for depth 4 in advance it is ahead of BGV at depth 1 and 2 (4.39x and 1.89x)
- rlwe is ahead on deep chains and packed vectors
- against real tfhe-rs integers it is 712x faster on a 16 bit multiplication and 86600x faster on a 127 bit field multiplication
- this is the 2024 research poc. newer pvac code exists and is not measured here
- no lattices. the poc carries lpn noise, in current pvac that noise is legacy and unused and the masks are mimc

## run

```bash
cd benchmarks
bash prepare.sh
RUN_MAIN=1 bash resume.sh
python3 verify_tables.py
```

the scheme itself, its build and its examples: [octra-labs/pvac_hfhe_cpp](https://github.com/octra-labs/pvac_hfhe_cpp)
