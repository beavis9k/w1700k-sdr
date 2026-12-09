FROM ubuntu:resolute

ARG DEBIAN_FRONTEND=noninteractive
ENV TZ="America/Salt Lake City"

RUN apt-get update

RUN apt-get install -y --no-install-recommends \
        g++ make git python3 openssl clang libfftw3-dev zlib1g-dev ca-certificates

RUN apt-get install -y --no-install-recommends \
        lld file wget cpio unzip rsync bc bzip2

RUN apt-get install -y --no-install-recommends \
        patch xxd llvm openssh-client

RUN apt-get install -y --no-install-recommends libsoapysdr-dev

COPY ./buildit.sh /buildit.sh

VOLUME [ "/src" ]

CMD [ "/buildit.sh" ]
