taf-quast 5.3.0-r2

QUAST evaluates genome and metagenome assemblies with reference-aware metrics,
no-reference summaries, MetaQUAST, QUAST-LG, and Icarus reports.

Usage:
  taf-quast [-h | --help]
  taf-quast [-v | --version]
  taf-quast [QUAST_OPTIONS...]
  taf-quast -- [QUAST_ARGS...]
  taf-quast COMMAND [ARGS...]
  taf-quast --compile [ARGS...]

Wrapper options:
  -h, --help       Show this TAFFISH app help
  -v, --version    Show TAFFISH package version
  --compile        Print generated shell code instead of running it
  --               Stop wrapper option parsing and pass following args to quast.py

Default upstream command:
  taf-quast -- --help
  taf-quast -- --version
  taf-quast -- contigs.fa -r reference.fa -o quast_out -t 8
  taf-quast -r reference.fa contigs.fa -o quast_out -t 8
  taf-quast -- contigs.fa --min-contig 0 --no-html --no-plots -o quick_out

Command mode:
  taf-quast quast.py contigs.fa -r reference.fa -o quast_out
  taf-quast metaquast.py contigs.fa -r ref1.fa,ref2.fa -o metaquast_out
  taf-quast quast-lg.py large_assembly.fa -r reference.fa -o quast_lg_out
  taf-quast icarus.py -R reference.fa -o icarus_out contigs.fa

Important wrapper detail:
  QUAST normally accepts assemblies as positional arguments. If the first
  argument is an assembly filename, use either "taf-quast -- contigs.fa ..."
  or command mode "taf-quast quast.py contigs.fa ...". A call such as
  "taf-quast contigs.fa" can be interpreted as command mode by the wrapper.
  Option-leading calls such as "taf-quast -r ref.fa contigs.fa" are passed to
  the default quast.py command.

Common QUAST options:
  -r FILE           Reference genome FASTA
  -g FILE           Gene/features file in GFF, BED, NCBI, or TXT format
  -o DIR            Output directory
  -t INT            Maximum threads
  -m INT            Minimum contig length
  --fast            Enable common speed-up options
  --no-html         Do not build HTML reports and Icarus viewers
  --no-plots        Do not draw static plots
  --no-icarus       Do not build Icarus viewers
  --k-mer-stats     Compute k-mer-based quality metrics
  --gene-finding    Predict genes
  --rna-finding     Predict ribosomal RNA genes with Barrnap

Packaged commands:
  quast.py, metaquast.py, quast-lg.py, icarus.py, python3, perl.

Packaged embedded tools:
  QUAST 5.3.0 release package with minimap2 2.28-r1209, precompiled BWA,
  precompiled BEDTools, precompiled GlimmerHMM, Barrnap, GeneMark components,
  sambamba, HTML/Icarus assets, and bundled test data.

Platform:
  Native platform is linux/amd64. The app wrapper declares Docker and Podman
  --platform linux/amd64, so arm64 hosts use amd64 emulation when supported.
  Native linux/arm64 is not claimed because the QUAST release includes x86-64
  linux_64 binary components.

License:
  TAFFISH app packaging: Apache-2.0.
  Upstream software: GPL-2.0-only with bundled third-party components.
  Bundled components, data, models, and external resources keep their
  own license terms.

Boundaries:
  This app installs the standard QUAST release package, not setup.py
  install_full. Offline full MetaQUAST reference discovery databases, BLAST
  downloads, Augustus/BUSCO databases, and GRIDSS downloads are not bundled.
  GeneMark, SILVA, Krona, and other bundled third-party components have their
  own license terms; check /opt/quast/LICENSE.txt before restricted or
  commercial use.
