# yak

yak counts k-mers and estimates the accuracy of genome assemblies and sequencing reads.

yak is developed by the [yak project](https://github.com/lh3/yak). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `yak` · `0.1-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/yak/0.1-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/yak) and [GHCR](https://github.com/taffish/yak/pkgs/container/yak).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

yak 0.1 reports `0.1-r56` and provides the `yak` command for k-mer counting, quality estimation and trio analyses. Select operations as subcommands such as `yak count`. The tool runs offline with your sequence files and k-mer tables.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install yak 0.1-r1
```

## Quick Start

Use a previously built `reads.yak` database and a new redirection target.

```sh
taf-yak-v0.1-r1 yak inspect reads.yak > reads.hist.tsv
```

Inspect the histogram in `reads.hist.tsv`.

## Usage

Show the TAFFISH wrapper help:

```sh
taf-yak --help
```

Show upstream yak usage and version:

```sh
taf-yak yak
taf-yak yak version
```

Count k-mers into a yak hash table:

```sh
taf-yak yak count -k31 -b37 -t8 -o reads.yak reads.fq.gz
```

Inspect a yak hash table or compare two spectra:

```sh
taf-yak yak inspect reads.yak > reads.hist.tsv
taf-yak yak inspect reads.yak assembly.yak > read-assembly.kqv.tsv
```

Estimate assembly or read quality values from a short-read k-mer spectrum:

```sh
taf-yak yak qv -t8 reads.yak assembly.fa.gz > assembly.qv.tsv
```

Run trio-aware analyses from paternal and maternal k-mer spectra:

```sh
taf-yak yak triobin -t8 paternal.yak maternal.yak contigs.fa > triobin.tsv
taf-yak yak trioeval -t8 paternal.yak maternal.yak phased_assembly.fa > trioeval.tsv
```

For yak subcommands, the supported script form is `taf-yak yak SUBCOMMAND ...`, which explicitly runs the upstream `yak` executable inside the container. Direct `taf-yak count ...` is interpreted by TAFFISH command mode as an attempt to run a container executable named `count`; `taf-yak -- count ...` has the same practical problem for yak subcommands. Use `taf-yak yak ...` in scripts.

### TAFFISH help

```sh
taf-yak-v0.1-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/yak/0.1-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Typical inputs are FASTA or FASTQ sequence files, including gzip-compressed files supported by yak through zlib. `yak count` writes binary `.yak` k-mer hash tables. `yak inspect`, `yak qv`, `yak triobin`, and `yak trioeval` write tabular text to stdout unless redirected.

For high-coverage short reads, upstream examples often use `yak count -b37`. For paired-end data, prepare a stream or file that contains the reads you want yak to count; this app does not perform lane merging or read management.

## Technical Details

Release: [v0.1-r1](https://github.com/taffish/yak/tree/v0.1-r1) · [Package manifest](https://github.com/taffish/yak/blob/fa255fa67af234842e4ce5684970249d8a13f8aa/taffish.toml) · Image: `ghcr.io/taffish/yak:0.1-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [yak](https://github.com/lh3/yak) 0.1-r56, "Yet another k-mer analyzer". Yak is used for k-mer counting, k-mer spectrum inspection, assembly/read QV estimation, and trio-aware k-mer analyses such as trio binning and phasing evaluation.

This app builds upstream tag `v0.1` from source and keeps TAFFISH command mode enabled. The TAFFISH package version is `0.1-r1`; the upstream runtime version printed by `yak version` is `0.1-r56`.

</details>

<details>
<summary>Packaged Commands</summary>

- `yak`
- `bash`
- `sh`
- `awk`
- `gzip`
- `zcat`

</details>

<details>
<summary>Boundaries</summary>

This app exposes the upstream yak command line in a pinned container. It does not run read alignment, assembly, trio assembly, reference download, database download, or workflow orchestration. It also does not validate whether a k-mer size, Bloom filter size, parental read set, or QV model is scientifically appropriate for a given dataset.

The image is intended to run offline after installation. No external reference genomes, k-mer databases, or models are downloaded at runtime.

</details>

<details>
<summary>Platform</summary>

The image is built natively for `linux/amd64` and `linux/arm64`. Yak is compiled from C source and links to zlib, pthread, libm, and libc. Runtime support includes `gzip`/`zcat` for common compressed FASTA/FASTQ workflows.

</details>

<details>
<summary>Metadata</summary>

- Upstream: <https://github.com/lh3/yak>
- Upstream tag: `v0.1`
- Upstream release page: <https://github.com/lh3/yak/releases/tag/v0.1>
- Upstream runtime version: `0.1-r56`
- TAFFISH release: `0.1-r1`
- TAFFISH app license: Apache-2.0
- Upstream license: MIT. The current upstream GitHub repository declares MIT; the `v0.1` source archive used for this build does not include a separate `LICENSE.txt`, so the image includes an `UPSTREAM-LICENSE-NOTE.txt` under `/opt/yak/share/doc/yak/`.
- Citation: Heng Li, yak: Yet another k-mer analyzer. No dedicated DOI or PMID was found for yak itself in the upstream repository.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: MIT.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
