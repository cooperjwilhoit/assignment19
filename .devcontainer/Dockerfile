FROM mcr.microsoft.com/devcontainers/miniconda:0-3
COPY environment.yml /tmp/environment.yml
RUN conda env update --name base --file /tmp/environment.yml && conda clean --all --yes
