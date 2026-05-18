taf-haphic 1.0.7-r1

TAFFISH wrapper for HapHiC, a fast, reference-independent, allele-aware Hi-C
scaffolding tool for haplotype-resolved and collapsed genome assemblies.

Usage:
  taf-haphic [TAF-APP-OPTION]
  taf-haphic [IN-CONTAINER-COMMAND] [ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Recommended commands:
  taf-haphic --help
  taf-haphic --version
  taf-haphic haphic --help
  taf-haphic haphic --version
  taf-haphic haphic check
  taf-haphic haphic pipeline --help
  taf-haphic haphic pipeline asm.fa HiC.filtered.bam nchrs
  taf-haphic haphic cluster asm.fa HiC.filtered.bam nchrs
  taf-haphic haphic reassign asm.fa full_links.pkl mcl_inflation_1.2.clusters.txt paired_links.clm --nclusters nchrs
  taf-haphic haphic sort asm.fa HT_links.pkl split_clms final_groups/group*.txt --processes 8
  taf-haphic haphic build asm.fa asm.fa HiC.filtered.bam final_tours/group*.tour
  taf-haphic haphic plot scaffolds.raw.agp HiC.filtered.bam
  taf-haphic haphic refsort scaffolds.raw.agp asm_to_ref.paf > scaffolds.refsort.agp

Command-mode note:
  This app exposes the upstream haphic command. Because TAFFISH command mode
  treats the first non-option argument as the in-container executable, call
  HapHiC subcommands as:

    taf-haphic haphic pipeline ...
    taf-haphic haphic sort ...
    taf-haphic haphic plot ...

  Do not use taf-haphic pipeline ... as the normal form; pipeline is a
  subcommand of haphic, not a separate executable in this image.

Included:
  - haphic command and scripts
  - bundled modified ALLHiC executable
  - bundled filter_bam, agp_to_fasta, and juicer utilities
  - bundled juicer_tools.1.9.9_jcuda.0.8.jar
  - Python 3.10 with numpy, scipy, scikit-learn, networkx, pysam, matplotlib,
    portion, sparse_dot_mkl, and related dependencies
  - samtools and Java for generated Juicebox helper scripts

Core HapHiC commands:
  pipeline   one-command scaffolding workflow
  cluster    preprocessing and Markov clustering
  reassign   reassignment and rescue of contigs
  sort       ordering/orientation with bundled ALLHiC optimization
  build      final scaffold, AGP, and FASTA construction
  plot       Hi-C contact-map visualization
  refsort    order/orient whole scaffolds for display using a reference PAF
  check      dependency check
  juicer     print guide for Juicebox visualization
  allhic     call the bundled modified ALLHiC executable

Bundled utility examples:
  taf-haphic filter_bam HiC.bam 1 --nm 3 --threads 8
  taf-haphic mock_agp_file.py scaffolds.fa > scaffolds.agp
  taf-haphic agp_to_fasta scaffolds.agp asm.fa > scaffolds.fa
  taf-haphic juicer
  taf-haphic allhic

Input-preparation note:
  HapHiC expects an assembly FASTA and filtered Hi-C alignments in BAM, pairs,
  or bgzipped pairs format. This image includes HapHiC filter_bam and samtools,
  but it does not include BWA, samblaster, chromap, minimap2, or wfmash. Use
  separate TAFFISH apps or site-local tools for alignment and PAF generation.
  HapHiC upstream recommends that the BAM input should not be coordinate-sorted.

Not included in this baseline image:
  - BWA or samblaster for Hi-C read alignment
  - chromap for pairs-format generation
  - minimap2 or wfmash for generating refsort PAF files
  - 3D-DNA, matlock, or external Juicebox scripts
  - Juicebox GUI/manual curation environment
  - uplot or jcvi for optional utility/simulation scripts
  - native linux/arm64 support

Platform:
  This release is native linux/amd64 only. Upstream bundles prebuilt x86-64
  executables and uses an MKL-backed dependency stack. The app embeds
  --platform linux/amd64 for Docker and Podman, so arm64 hosts can use normal
  Docker/Podman amd64 emulation:

    TAFFISH_CONTAINER_BACKEND=docker taf-haphic haphic --version
    TAFFISH_CONTAINER_BACKEND=podman taf-haphic haphic --version

  This is emulation, not native arm64 support. Apptainer compatibility depends
  on the host and site configuration.

Container:
  image: ghcr.io/taffish/haphic:1.0.7-r1
  supported backends: docker, podman, apptainer
  native platform: linux/amd64

Upstream:
  project: HapHiC
  source: https://github.com/zengxiaofei/HapHiC
  release: https://github.com/zengxiaofei/HapHiC/releases/tag/v1.0.7
  license: BSD-3-Clause
  citation: Zeng et al. 2024, Nature Plants
  doi: 10.1038/s41477-024-01755-3
  pmid: 39103456
