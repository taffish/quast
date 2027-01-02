# QUAST

QUAST reports quality metrics for genome and metagenome assemblies with or without a reference genome.

QUAST is developed by the [QUAST project](https://github.com/ablab/quast). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `quast` · `5.3.0-r2`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/quast/5.3.0-r2/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/quast) and [GHCR](https://github.com/taffish/quast/pkgs/container/quast).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

QUAST 5.3.0 includes these four Linux amd64 entry points. Name the script after the launcher.

- **Assembly assessment** — `quast.py` is the default. `metaquast.py` covers metagenome assemblies and `quast-lg.py` covers large genomes.
- **Reports** — `icarus.py` generates interactive HTML visualizations with bundled viewer assets.

Full MetaQUAST reference discovery databases, BLAST downloads, Augustus/BUSCO data and GRIDSS downloads are separate. Optional features may fetch resources over the network.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`.

```sh
taf update
taf install quast 5.3.0-r2
```

## Quick Start

Use the assembly in `contigs.fa`, a reference in `reference.fa` and a fresh `quast_out/` path.

```sh
taf-quast-v5.3.0-r2 quast.py contigs.fa -r reference.fa -o quast_out -t 8
```

Open `quast_out/report.html` or inspect the summary table in `quast_out/report.tsv`.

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

### TAFFISH help

```sh
taf-quast-v5.3.0-r2 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/quast/5.3.0-r2/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Outputs

Typical QUAST outputs include:

- `report.txt`: human-readable summary table.
- `report.tsv`: tab-separated summary table for parsing.
- `report.html`: interactive HTML report when HTML output is enabled.
- `icarus.html` and `icarus_viewers/`: Icarus viewers when Icarus output is enabled.
- `contigs_reports/`: reference-aware misassembly and alignment details.
- `reads_stats/`: read-mapping statistics when read inputs are provided.
- `k_mer_stats/`: k-mer metrics when `--k-mer-stats` is enabled.

Use `--no-html`, `--no-plots`, or `--no-icarus` for faster text-focused runs.

## Technical Details

Release: [v5.3.0-r2](https://github.com/taffish/quast/tree/v5.3.0-r2) · [Package manifest](https://github.com/taffish/quast/blob/441cbd7277a0862e2ea1326a27a02ef62d98a651/taffish.toml) · Image: `ghcr.io/taffish/quast:5.3.0-r2`

<details>
<summary>Package overview</summary>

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

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install this release from TAFFISH Hub:

```sh
taf update
taf install quast
```

Install the exact release:

```sh
taf install quast 5.3.0-r2
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Runtime Contents</summary>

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

</details>

<details>
<summary>Platform</summary>

This app is declared native `linux/amd64` only. The QUAST release package
contains x86-64 `linux_64` binaries such as sambamba and GeneMark components.
The TAFFISH wrapper therefore embeds Docker/Podman `--platform linux/amd64`.
On arm64 hosts such as Apple Silicon Macs, Docker or Podman may run the image
through amd64 emulation; this is not native linux/arm64 support.

</details>

<details>
<summary>Smoke Coverage</summary>

Smoke tests are self-contained and run without network access. They check:

- QUAST package version and runtime revision: `QUAST v5.3.0, c3eb988a`.
- MetaQUAST, QUAST-LG, and Icarus version/help surfaces.
- Embedded minimap2 `2.28-r1209`, BWA, BEDTools, GlimmerHMM, Barrnap, and
  sambamba availability, including compiled BWA/BEDTools checks.
- A bundled-test-data reference-aware QUAST run that produces `report.txt` and
  `report.tsv` and reports contig and genome-fraction metrics.

The smoke tests verify container integrity and representative basic behavior;
they do not replace full scientific validation on real assemblies.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-2.0-only with bundled third-party components.

### Licensing

QUAST itself is distributed under GPLv2. The release package also bundles
third-party tools and data with separate license terms, including GeneMark,
SILVA-related terms for MetaQUAST reference discovery, Krona, minimap2, BWA,
BEDTools, GlimmerHMM, Barrnap, and others. The TAFFISH app repository `LICENSE` is Apache-2.0. The upstream
`LICENSE.txt` remains present in the image at `/opt/quast/LICENSE.txt`. Review it before restricted, non-academic, or
commercial use.

### License Boundary

The TAFFISH app packaging files are licensed under Apache-2.0. The packaged upstream QUAST software is covered by: GPL-2.0-only with bundled third-party components. Bundled third-party components, datasets, models, and external resources keep their own license terms.

### Upstream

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

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
