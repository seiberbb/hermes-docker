FROM ubuntu:latest
RUN apt-get update && apt-get install -y \
    bash git curl wget python3 python3-venv build-essential sudo chromium \
    libgtk-3-0 libnotify4 libxss1 libxtst6 xdg-utils libsecret-1-0 openssl \
    && rm -rf /var/lib/apt/lists/*
RUN rm /usr/bin/browse

# 1) Free uid/gid 1000 — Ubuntu 24.04's stock 'ubuntu' user claims it
RUN userdel ubuntu 

# create opencode user
RUN useradd -m -s /bin/bash -U -u 1000 opencode 

RUN echo "opencode ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

# set opencode as default user
USER opencode
ENV HOME /home/opencode
WORKDIR $HOME

# Install nvm
# Use bash for the shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Create a script file sourced by both interactive and non-interactive bash shells
ENV BASH_ENV="${HOME:-/root}/.bash_env"
RUN touch "${BASH_ENV}"
RUN echo '. "${BASH_ENV}"' >> ~/.bashrc

# Download and install nvm

RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.42.0/install.sh | PROFILE="${BASH_ENV}" bash
RUN echo node > .nvmrc
RUN nvm install

RUN npx playwright install-deps chromium

# install opencode
RUN curl -fsSL https://opencode.ai/v2/install | bash
RUN curl -fsSL https://opencode.ai/browse/install | bash

RUN mkdir -p /home/opencode/.local/share/opencode \
    && mkdir -p /home/opencode/.config/opencode \
    && mkdir -p /home/opencode/.local/share/browse \
    && mkdir -p /home/opencode/.config/browse \
    && mkdir -p /home/opencode/.meteor \
    && mkdir -p /home/opencode/workspace \
    && chown -R opencode:opencode /home/opencode

WORKDIR /home/opencode/workspace

ENV PATH="/home/opencode/.opencode/bin:$PATH"
ENTRYPOINT ["/home/opencode/.opencode/bin/opencode"]
