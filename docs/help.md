taf-haphic 1.0.7-r2

TAFFISH wrapper for HapHiC, a fast reference-independent, allele-aware Hi-C
scaffolding tool for haplotype-resolved and collapsed genome assemblies.

Usage:
  taf-haphic [TAF-APP-OPTION]
  taf-haphic [IN-CONTAINER-COMMAND] [ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Examples:
  taf-haphic haphic --help
  taf-haphic haphic --version
  taf-haphic haphic check
  taf-haphic haphic pipeline asm.fa HiC.filtered.bam nchrs
  taf-haphic haphic cluster asm.fa HiC.filtered.bam nchrs
  taf-haphic haphic reassign asm.fa full_links.pkl clusters.txt paired_links.clm --nclusters nchrs
  taf-haphic haphic sort asm.fa HT_links.pkl split_clms final_groups/group*.txt --processes 8
  taf-haphic haphic build asm.fa asm.fa HiC.filtered.bam final_tours/group*.tour
  taf-haphic haphic plot scaffolds.raw.agp HiC.filtered.bam
  taf-haphic haphic refsort scaffolds.raw.agp asm_to_ref.paf > scaffolds.refsort.agp

Command mode:
  HapHiC subcommands belong to the haphic executable. Use:

    taf-haphic haphic pipeline ...
    taf-haphic haphic sort ...
    taf-haphic haphic plot ...

  Do not use taf-haphic pipeline ... as the normal form; pipeline is not a
  separate executable in this image.

Included:
  haphic command and scripts, modified ALLHiC, filter_bam, agp_to_fasta,
  juicer utilities, juicer_tools jar, Python 3.10 dependencies, samtools, and
  Java for generated Juicebox helper scripts.

Core commands:
  pipeline, cluster, reassign, sort, build, plot, refsort, check, juicer,
  allhic.

Utility examples:
  taf-haphic filter_bam HiC.bam 1 --nm 3 --threads 8
  taf-haphic mock_agp_file.py scaffolds.fa > scaffolds.agp
  taf-haphic agp_to_fasta scaffolds.agp asm.fa > scaffolds.fa
  taf-haphic juicer
  taf-haphic allhic

Input preparation:
  HapHiC expects assembly FASTA plus filtered Hi-C alignments in BAM, pairs, or
  bgzipped pairs format. This image includes filter_bam and samtools, but does
  not include BWA, samblaster, chromap, minimap2, or wfmash.

Not included:
  BWA, samblaster, chromap, minimap2, wfmash, 3D-DNA, matlock, external
  Juicebox scripts, Juicebox GUI/manual curation, uplot, or jcvi.

Platform:
  Native platform is linux/amd64 only. Docker and Podman runs embed
  --platform linux/amd64 so arm64 hosts can use amd64 emulation. This is not
  native arm64 support. Apptainer depends on host/site compatibility.

Container:
  image: ghcr.io/taffish/haphic:1.0.7-r2

Upstream:
  source:  https://github.com/zengxiaofei/HapHiC
  release: v1.0.7
  license: BSD-3-Clause
  citation: Zeng et al. 2024, doi:10.1038/s41477-024-01755-3
