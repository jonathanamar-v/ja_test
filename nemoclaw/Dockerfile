FROM ubuntu:22.04

ARG NB_USER=nemoclaw
ARG NB_UID=1010
ARG NB_GID=1000
ARG WORKDIR=/home/${NB_USER}

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -yq \
    sudo \
    curl \
    wget \
    git \
    jq \
    zstd \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/* \
    && curl -sLo /usr/local/bin/ttyd https://github.com/tsl0922/ttyd/releases/download/1.7.7/ttyd.x86_64 \
    && chmod +x /usr/local/bin/ttyd

RUN groupadd --gid ${NB_GID} ${NB_USER} || true \
    && useradd --uid ${NB_UID} --gid ${NB_GID} --create-home \
       --home-dir ${WORKDIR} --shell /bin/bash ${NB_USER} \
    && echo "${NB_USER} ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/${NB_USER} \
    && chmod 0440 /etc/sudoers.d/${NB_USER} \
    && mkdir -p /workspace \
    && chown -R ${NB_UID}:${NB_GID} ${WORKDIR} /workspace /tmp

ENV HOME=${WORKDIR}
WORKDIR ${WORKDIR}

USER ${NB_USER}
