ARG YAK_VERSION=0.1
ARG YAK_SOURCE_SHA256=a4237af25005eb8e7e721519c62d6bbcf203bf0a572506af63c3f6ecb6b11836
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG YAK_VERSION
ARG YAK_SOURCE_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        gcc \
        gzip \
        make \
        mawk \
        tar \
        zlib1g-dev \
    ; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/yak

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/lh3/yak/archive/refs/tags/v${YAK_VERSION}.tar.gz" \
      -o yak.tar.gz; \
    echo "${YAK_SOURCE_SHA256}  yak.tar.gz" | sha256sum -c -; \
    tar -xzf yak.tar.gz --strip-components=1; \
    make -j1; \
    install -D -m 0755 yak /opt/yak/bin/yak; \
    mkdir -p /opt/yak/share/doc/yak; \
    cp -a README.md misc /opt/yak/share/doc/yak/; \
    printf "%s\n" "${YAK_VERSION}" > /opt/yak/share/doc/yak/VERSION; \
    printf "%s\n" "0.1-r56" > /opt/yak/share/doc/yak/RUNTIME_VERSION; \
    printf "%s\n" \
      "The v${YAK_VERSION} source archive does not include LICENSE.txt; the upstream GitHub repository currently declares yak as MIT licensed." \
      > /opt/yak/share/doc/yak/UPSTREAM-LICENSE-NOTE.txt; \
    /opt/yak/bin/yak version | grep -F "0.1-r56" >/dev/null; \
    /opt/yak/bin/yak 2>&1 | grep -F "Usage: yak <command> <argument>" >/dev/null; \
    ldd /opt/yak/bin/yak | grep -E "libz|libc" >/dev/null

RUN set -eux; \
    tmp=/tmp/taf-yak-build-core; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    awk -v asm="$tmp/asm.fa" -v reads="$tmp/reads.fq" 'BEGIN{srand(1); nts="ACGT"; printf ">asm\n" > asm; for(i=1;i<=2000;i++){b=substr(nts,int(rand()*4)+1,1); seq=seq b; printf b > asm} printf "\n" > asm; for(r=1;r<=20;r++){start=1+int(rand()*1800); read=substr(seq,start,100); printf "@r%d\n%s\n+\n", r, read > reads; for(j=1;j<=100;j++) printf "I" > reads; printf "\n" > reads}}'; \
    /opt/yak/bin/yak count -k21 -p10 -K100k -t1 -o "$tmp/reads.yak" "$tmp/reads.fq"; \
    test -s "$tmp/reads.yak"; \
    /opt/yak/bin/yak inspect "$tmp/reads.yak" > "$tmp/hist.tsv"; \
    grep -F "HS" "$tmp/hist.tsv" >/dev/null; \
    /opt/yak/bin/yak qv -t1 "$tmp/reads.yak" "$tmp/asm.fa" > "$tmp/qv.tsv"; \
    grep -F "QV" "$tmp/qv.tsv" >/dev/null; \
    rm -rf "$tmp"

RUN set -eux; \
    tmp=/tmp/taf-yak-build-trio; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    awk -v pat="$tmp/pat.fa" -v mat="$tmp/mat.fa" -v asm="$tmp/asm.fa" 'BEGIN{srand(7); nts="ACGT"; printf ">pat\n" > pat; for(i=1;i<=500;i++){b=substr(nts,int(rand()*4)+1,1); pseq=pseq b; printf b > pat} printf "\n" > pat; printf ">mat\n" > mat; for(i=1;i<=500;i++){b=substr(nts,int(rand()*4)+1,1); mseq=mseq b; printf b > mat} printf "\n" > mat; printf ">pat_ctg\n%s\n>mat_ctg\n%s\n", pseq, mseq > asm}'; \
    /opt/yak/bin/yak count -k21 -p10 -K100k -t1 -o "$tmp/pat.yak" "$tmp/pat.fa"; \
    /opt/yak/bin/yak count -k21 -p10 -K100k -t1 -o "$tmp/mat.yak" "$tmp/mat.fa"; \
    /opt/yak/bin/yak triobin -c1 -d1 -t1 "$tmp/pat.yak" "$tmp/mat.yak" "$tmp/asm.fa" > "$tmp/triobin.tsv"; \
    grep -F "pat_ctg" "$tmp/triobin.tsv" >/dev/null; \
    grep -F "mat_ctg" "$tmp/triobin.tsv" >/dev/null; \
    /opt/yak/bin/yak trioeval -c1 -d1 -n1 -t1 "$tmp/pat.yak" "$tmp/mat.yak" "$tmp/asm.fa" > "$tmp/trioeval.tsv"; \
    grep -F "S" "$tmp/trioeval.tsv" >/dev/null; \
    grep -F "W" "$tmp/trioeval.tsv" >/dev/null; \
    grep -F "H" "$tmp/trioeval.tsv" >/dev/null; \
    rm -rf "$tmp"

FROM debian:12-slim

ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        bash \
        ca-certificates \
        gzip \
        libgcc-s1 \
        mawk \
        zlib1g \
    ; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/yak /opt/yak

RUN set -eux; \
    ln -s /opt/yak/bin/yak /usr/local/bin/yak; \
    yak version | grep -F "0.1-r56" >/dev/null; \
    yak 2>&1 | grep -F "Usage: yak <command> <argument>" >/dev/null; \
    yak count 2>&1 | grep -F "Usage: yak count" >/dev/null; \
    yak qv 2>&1 | grep -F "Usage: yak qv" >/dev/null; \
    yak triobin 2>&1 | grep -F "Usage: yak triobin" >/dev/null; \
    yak trioeval 2>&1 | grep -F "Usage: yak trioeval" >/dev/null; \
    yak inspect 2>&1 | grep -F "Usage: yak inspect" >/dev/null; \
    ldd "$(command -v yak)" | grep -E "libz|libc" >/dev/null

RUN set -eux; \
    tmp=/tmp/taf-yak-runtime-core; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    awk -v asm="$tmp/asm.fa" -v reads="$tmp/reads.fq" 'BEGIN{srand(1); nts="ACGT"; printf ">asm\n" > asm; for(i=1;i<=2000;i++){b=substr(nts,int(rand()*4)+1,1); seq=seq b; printf b > asm} printf "\n" > asm; for(r=1;r<=20;r++){start=1+int(rand()*1800); read=substr(seq,start,100); printf "@r%d\n%s\n+\n", r, read > reads; for(j=1;j<=100;j++) printf "I" > reads; printf "\n" > reads}}'; \
    yak count -k21 -p10 -K100k -t1 -o "$tmp/reads.yak" "$tmp/reads.fq"; \
    test -s "$tmp/reads.yak"; \
    yak inspect "$tmp/reads.yak" > "$tmp/hist.tsv"; \
    grep -F "HS" "$tmp/hist.tsv" >/dev/null; \
    yak qv -t1 "$tmp/reads.yak" "$tmp/asm.fa" > "$tmp/qv.tsv"; \
    grep -F "QV" "$tmp/qv.tsv" >/dev/null; \
    rm -rf "$tmp"

RUN set -eux; \
    tmp=/tmp/taf-yak-runtime-trio; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    awk -v pat="$tmp/pat.fa" -v mat="$tmp/mat.fa" -v asm="$tmp/asm.fa" 'BEGIN{srand(7); nts="ACGT"; printf ">pat\n" > pat; for(i=1;i<=500;i++){b=substr(nts,int(rand()*4)+1,1); pseq=pseq b; printf b > pat} printf "\n" > pat; printf ">mat\n" > mat; for(i=1;i<=500;i++){b=substr(nts,int(rand()*4)+1,1); mseq=mseq b; printf b > mat} printf "\n" > mat; printf ">pat_ctg\n%s\n>mat_ctg\n%s\n", pseq, mseq > asm}'; \
    yak count -k21 -p10 -K100k -t1 -o "$tmp/pat.yak" "$tmp/pat.fa"; \
    yak count -k21 -p10 -K100k -t1 -o "$tmp/mat.yak" "$tmp/mat.fa"; \
    yak triobin -c1 -d1 -t1 "$tmp/pat.yak" "$tmp/mat.yak" "$tmp/asm.fa" > "$tmp/triobin.tsv"; \
    grep -F "pat_ctg" "$tmp/triobin.tsv" >/dev/null; \
    grep -F "mat_ctg" "$tmp/triobin.tsv" >/dev/null; \
    yak trioeval -c1 -d1 -n1 -t1 "$tmp/pat.yak" "$tmp/mat.yak" "$tmp/asm.fa" > "$tmp/trioeval.tsv"; \
    grep -F "S" "$tmp/trioeval.tsv" >/dev/null; \
    grep -F "W" "$tmp/trioeval.tsv" >/dev/null; \
    grep -F "H" "$tmp/trioeval.tsv" >/dev/null; \
    rm -rf "$tmp"

ENV PATH=/opt/yak/bin:${PATH}
ENV YAK_HOME=/opt/yak

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=yak
