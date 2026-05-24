# taf-quast

TAFFISH wrapper for [QUAST](https://github.com/ablab/quast), the QUality
ASsessment Tool for genome and metagenome assembly evaluation. QUAST includes
the standard genome assembly evaluator, MetaQUAST, QUAST-LG, and Icarus.

This app packages upstream QUAST `5.3.0` from the official release asset
`quast-5.3.0.tar.gz`. QUAST 5.3.0 is the first upstream release that supports
only Python 3 and 64-bit Linux/macOS, and it updates the embedded minimap2 to
`2.28`.

Package metadata:

```text
name: quast
command: taf-quast
version: 5.3.0-r2
kind: tool
image: ghcr.io/taffish/quast:5.3.0-r2
upstream release: quast_5.3.0
upstream runtime version: QUAST v5.3.0, c3eb988a
native platform: linux/amd64
```

## Install

After the TAFFISH Hub index has been updated:

```sh
taf update
taf install quast
```

Install the exact release:

```sh
taf install quast 5.3.0-r2
```

For local testing before the app is published to the public index:

```sh
taf install --from .
```

## Usage

Show TAFFISH wrapper help and package version:

```sh
taf-quast --help
taf-quast --version
```

Show upstream QUAST help and version:

```sh
taf-quast -- --help
taf-quast -- --version
taf-quast quast.py --version
```

QUAST normally accepts assembly FASTA files as positional arguments. Because
TAFFISH command mode treats a non-option first argument as a command inside the
container, use `--` or explicit command mode when the first QUAST argument is an
assembly filename:

```sh
taf-quast -- contigs.fa -r reference.fa -o quast_out -t 8
taf-quast quast.py contigs.fa -r reference.fa -o quast_out -t 8
```

Option-leading calls can use the default command directly:

```sh
taf-quast -r reference.fa contigs.fa -o quast_out -t 8
```

Run a no-reference quick summary:

```sh
taf-quast -- contigs.fa --min-contig 0 --no-html --no-plots -o quick_out
```

Run MetaQUAST on a metagenome assembly with supplied references:

```sh
taf-quast metaquast.py contigs.fa -r ref1.fa,ref2.fa -o metaquast_out -t 8
```

Run QUAST-LG:

```sh
taf-quast quast-lg.py large_assembly.fa -r reference.fa -o quast_lg_out -t 16
```

Run Icarus:

```sh
taf-quast icarus.py -R reference.fa -o icarus_out contigs.fa
```

## Outputs

Typical QUAST outputs include:

- `report.txt`: human-readable summary table.
- `report.tsv`: tab-separated summary table for parsing.
- `report.html`: interactive HTML report when HTML output is enabled.
- `icarus.html` and `icarus_viewers/`: Icarus viewers when Icarus output is enabled.
- `contigs_reports/`: reference-aware misassembly and alignment details.
- `reads_stats/`: read-mapping statistics when read inputs are provided.
- `k_mer_stats/`: k-mer metrics when `--k-mer-stats` is enabled.

Use `--no-html`, `--no-plots`, or `--no-icarus` for faster text-focused runs.

## Runtime Contents

The image uses the official QUAST 5.3.0 release tarball and runs upstream
`install.sh` during the image build to precompile the standard package in place.
The runtime keeps the upstream package under `/opt/quast` and places `/opt/quast`
on `PATH`.

Packaged user-facing commands:

- `quast.py`
- `metaquast.py`
- `quast-lg.py`
- `icarus.py`

Packaged embedded components include minimap2 `2.28-r1209`, precompiled BWA,
precompiled BEDTools, precompiled GlimmerHMM, Barrnap, GeneMark components,
sambamba, HTML/Icarus assets, and the upstream test data. Python 3, Perl,
Matplotlib, gzip, bzip2, and common runtime libraries are installed in the
container.

This app does not run `setup.py install_full`. Offline full MetaQUAST reference
discovery databases, BLAST downloads, Augustus/BUSCO databases, and GRIDSS
downloads are not bundled. Some of those workflows can still be prepared
outside this app or downloaded by QUAST when network and upstream license terms
allow, but they are not part of the smoke-tested offline runtime surface.

## Platform

This app is declared native `linux/amd64` only. The QUAST release package
contains x86-64 `linux_64` binaries such as sambamba and GeneMark components.
The TAFFISH wrapper therefore embeds Docker/Podman `--platform linux/amd64`.
On arm64 hosts such as Apple Silicon Macs, Docker or Podman may run the image
through amd64 emulation; this is not native linux/arm64 support.

## Licensing

QUAST itself is distributed under GPLv2. The release package also bundles
third-party tools and data with separate license terms, including GeneMark,
SILVA-related terms for MetaQUAST reference discovery, Krona, minimap2, BWA,
BEDTools, GlimmerHMM, Barrnap, and others. The TAFFISH app repository `LICENSE` is Apache-2.0. The upstream
`LICENSE.txt` remains present in the image at `/opt/quast/LICENSE.txt`. Review it before restricted, non-academic, or
commercial use.

## Smoke Coverage

Smoke tests are self-contained and run without network access. They check:

- QUAST package version and runtime revision: `QUAST v5.3.0, c3eb988a`.
- MetaQUAST, QUAST-LG, and Icarus version/help surfaces.
- Embedded minimap2 `2.28-r1209`, BWA, BEDTools, GlimmerHMM, Barrnap, and
  sambamba availability, including compiled BWA/BEDTools checks.
- A bundled-test-data reference-aware QUAST run that produces `report.txt` and
  `report.tsv` and reports contig and genome-fraction metrics.

The smoke tests verify container integrity and representative basic behavior;
they do not replace full scientific validation on real assemblies.

## License Boundary

The TAFFISH app packaging files are licensed under Apache-2.0. The packaged upstream QUAST software is covered by: GPL-2.0-only with bundled third-party components. Bundled third-party components, datasets, models, and external resources keep their own license terms.

## Upstream

- Source: <https://github.com/ablab/quast>
- Release: <https://github.com/ablab/quast/releases/tag/quast_5.3.0>
- Manual: <http://quast.sf.net/manual.html>
- Release asset: `quast-5.3.0.tar.gz`
- Release asset SHA256:
  `ac9dba03ef9d0a51d7a9e2c56826104e78f340f6263a3ad393648442debc74ec`
- Tag/branch commit: `c3eb988a2fa8a815e1b0bfff55a58cb8d6ff0152`

Recommended citations include Gurevich et al. 2013 for QUAST, Mikheenko et al.
2018 for QUAST-LG, and Mikheenko et al. 2023 for WebQUAST/latest QUAST
documentation.
