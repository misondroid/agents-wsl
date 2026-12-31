
# ベースイメージ
FROM debian:trixie-slim AS base
ARG USER_NAME
ARG USER_ID
ARG GROUP_ID
ARG GROUP_NAME
ARG NODE_VERSION
ARG PYTHON_VERSION
ARG SHARED_VOLUME
ARG LANG
ARG HOMEBREW_INSTALLER_URL=https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh
ARG NODESOURCE_URL=https://deb.nodesource.com/setup_${NODE_VERSION}.x
ARG PYENV_INSTALLER_URL=https://pyenv.run
ARG SUDOERS_FILE=/etc/sudoers.d/${USER_NAME}
ARG APT_GET_INSTALL_OPTIONS=--no-install-recommends
COPY packages/apt.txt /tmp/apt.txt
COPY etc/fstab /etc/fstab
COPY etc/wsl.conf /etc/wsl.conf
RUN set -xe && apt update && apt install -y $(cat /tmp/apt.txt) && rm -f /tmp/apt.txt && \
    useradd -u ${USER_ID} -G docker -m -s /bin/bash ${USER_NAME} && \
    echo "${USER_NAME} ALL=(ALL) NOPASSWD:ALL" >> ${SUDOERS_FILE} && \
    curl -fsSL ${NODESOURCE_URL} | bash - && \
    apt install -y nodejs ${APT_GET_INSTALL_OPTIONS} && \
    corepack enable && corepack prepare pnpm@$latest --activate && \
    locale-gen && update-locale LANG=${LANG} && mkdir -p ${SHARED_VOLUME} && \
    echo "[user] \ndefault=${USER_NAME}" >> /etc/wsl.conf
# ユーザー環境で Pyenv と Homebrew をインストール
FROM base AS user
ARG USER_HOME=/home/${USER_NAME}
USER ${USER_NAME}
WORKDIR ${USER_HOME}
COPY packages/brew.txt /tmp/brew.txt
COPY bashrc ${USER_HOME}/.bashrc
COPY bashrc.d ${USER_HOME}/.bashrc.d
COPY ssh ${USER_HOME}/.ssh 
RUN sudo chmod -R 700 ~/.ssh && \
    sudo chown ${USER_NAME}:${GROUP_NAME} -R ~/.ssh && \ 
    curl -fsSL ${PYENV_INSTALLER_URL} | bash && \
    curl -fsSL ${HOMEBREW_INSTALLER_URL} | bash && \
    export PYENV_ROOT="$HOME/.pyenv" && \
    export PATH="$PYENV_ROOT/bin:$PATH" && \
    eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)" && \
    eval "$(pyenv init -)" && \
    pyenv install ${PYTHON_VERSION} && pyenv global ${PYTHON_VERSION} && \
    brew install $(cat /tmp/brew.txt) && sudo rm -rf /tmp/* && \
    sudo apt clean && sudo apt autoremove -y && sudo apt autoclean -y && \
    brew cleanup --prune=all
