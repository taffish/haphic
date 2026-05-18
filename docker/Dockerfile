FROM mambaorg/micromamba:1.5.10-bookworm-slim

ARG HAPHIC_VERSION=1.0.7
ARG HAPHIC_SHA256=66ea84d499bd24b2f207d2adcee91f9419b4136f18101916a64dae6ea60d76a5

USER root

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            ca-certificates \
            curl; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

USER mambauser

RUN micromamba install -y -n base \
      -c conda-forge \
      -c bioconda \
      "python=3.10.14" \
      "mkl=2024.2.0" \
      "sparse_dot_mkl=0.9.4" \
      "numpy=1.26.4" \
      "scipy=1.14.0" \
      "matplotlib=3.9.1" \
      "scikit-learn=1.5.1" \
      "networkx=3.3" \
      "portion=2.4.2" \
      "pip" \
      "samtools" \
      "openjdk=17" \
 && micromamba run -n base python -m pip install --no-cache-dir "pysam==0.20.0" \
 && micromamba clean -a -y

ENV PATH=/opt/conda/bin:${PATH}
ENV LD_LIBRARY_PATH=/opt/conda/lib
ENV PYTHONNOUSERSITE=1

USER root

WORKDIR /tmp/build

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/zengxiaofei/HapHiC/archive/refs/tags/v${HAPHIC_VERSION}.tar.gz" \
      -o haphic.tar.gz; \
    echo "${HAPHIC_SHA256}  haphic.tar.gz" | sha256sum -c -; \
    mkdir -p /opt/haphic; \
    tar -xzf haphic.tar.gz --strip-components=1 -C /opt/haphic; \
    chmod -R a+rX /opt/haphic; \
    chmod 0755 /opt/haphic/haphic \
               /opt/haphic/scripts/*.py \
               /opt/haphic/scripts/allhic \
               /opt/haphic/utils/*.py \
               /opt/haphic/utils/filter_bam \
               /opt/haphic/utils/agp_to_fasta \
               /opt/haphic/utils/juicer; \
    ln -sf /opt/haphic/haphic /usr/local/bin/haphic; \
    ln -sf /opt/haphic/scripts/allhic /usr/local/bin/allhic; \
    ln -sf /opt/haphic/utils/filter_bam /usr/local/bin/filter_bam; \
    ln -sf /opt/haphic/utils/agp_to_fasta /usr/local/bin/agp_to_fasta; \
    ln -sf /opt/haphic/utils/juicer /usr/local/bin/juicer; \
    rm -rf /tmp/build

ENV PATH=/opt/haphic:/opt/haphic/scripts:/opt/haphic/utils:/opt/haphic/simulation:/opt/conda/bin:${PATH}

RUN set -eux; \
    haphic --version | grep -F "HapHiC ${HAPHIC_VERSION}" >/dev/null; \
    haphic --help | grep -F "Usage: haphic" >/dev/null; \
    haphic pipeline --help | grep -F "usage:" >/dev/null; \
    haphic sort --help | grep -F "ALLHiC" >/dev/null; \
    haphic plot --help | grep -F "alignments" >/dev/null; \
    haphic refsort --help | grep -F "PAF" >/dev/null; \
    haphic check | grep -F "sparse_dot_mkl" >/dev/null; \
    command -v allhic >/dev/null; \
    command -v filter_bam >/dev/null; \
    command -v agp_to_fasta >/dev/null; \
    command -v juicer >/dev/null; \
    command -v samtools >/dev/null; \
    command -v java >/dev/null; \
    python -c "import pysam, portion, numpy, scipy, sklearn, networkx, sparse_dot_mkl, matplotlib"

RUN set -eux; \
    mkdir -p /tmp/haphic-check; \
    cd /tmp/haphic-check; \
    printf ">ctg1\nACGTACGTACGTACGTACGT\n>ctg2\nTTTTCCCCAAAAGGGG\n" > asm.fa; \
    mock_agp_file.py asm.fa > asm.agp; \
    grep -F "ctg1" asm.agp >/dev/null; \
    printf "scaffold_1\t1\t20\t1\tW\tctg1\t1\t20\t+\nscaffold_1\t21\t120\t2\tN\t100\tscaffold\tyes\tmap\nscaffold_1\t121\t136\t3\tW\tctg2\t1\t16\t+\n" > scaffolds.agp; \
    printf "ctg1\t20\t0\t20\t+\tchr1\t1000\t100\t120\t20\t20\t60\nctg2\t16\t0\t16\t+\tchr1\t1000\t200\t216\t16\t16\t60\n" > asm_to_ref.paf; \
    haphic refsort scaffolds.agp asm_to_ref.paf --fasta asm.fa > scaffolds.refsort.agp; \
    test -s scaffolds.refsort.agp; \
    test -s scaffolds.refsort.fa; \
    grep -F "ctg1" scaffolds.refsort.agp >/dev/null; \
    cd /; \
    rm -rf /tmp/haphic-check

WORKDIR /root

ENTRYPOINT []
CMD ["/bin/bash"]

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=haphic
