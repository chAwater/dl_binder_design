FROM mambaorg/micromamba:cuda11.8.0-ubuntu22.04

ARG MAMBA_DOCKERFILE_ACTIVATE=1

WORKDIR /tmp

COPY --chown=$MAMBA_USER:$MAMBA_USER . /tmp/dl_binder_design

# ENV_NAME=proteinmpnn_binder_design
RUN micromamba env create -f /tmp/dl_binder_design/include/proteinmpnn_fastrelax.yml

# ENV_NAME=af2_binder_design
RUN micromamba env create -f /tmp/dl_binder_design/include/af2_binder_design.yml

RUN micromamba clean --all --yes

