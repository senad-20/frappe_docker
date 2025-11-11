FROM registry.access.redhat.com/ubi9/ubi-minimal AS bench

LABEL maintainer="akwad"

# Base dependencies
RUN microdnf install -y dnf && \
    dnf install -y \
      git wget shadow-utils gettext sudo vim-minimal grep tar \
      glibc-langpack-en cronie findutils \
      gcc gcc-c++ make pkg-config \
      libffi-devel zlib-devel sqlite-devel xz-devel ncurses-devel file tzdata \
      libpq-devel \
      python3 python3-pip \
      openssl-devel bzip2-devel \
      postgresql postgresql-devel \
      mariadb-connector-c mariadb-connector-c-devel \
      dejavu-sans-fonts dejavu-serif-fonts dejavu-sans-mono-fonts && \
    dnf clean all

# wkhtmltopdf
ARG WKHTMLTOPDF_VERSION=0.12.6.1-2
RUN wget -O /tmp/wkhtmltox.rpm \
      https://github.com/wkhtmltopdf/packaging/releases/download/${WKHTMLTOPDF_VERSION}/wkhtmltox-${WKHTMLTOPDF_VERSION}.almalinux9.x86_64.rpm && \
    rpm -ivh --nodeps /tmp/wkhtmltox.rpm && \
    rm -f /tmp/wkhtmltox.rpm

ENV LANG=en_US.UTF-8 \
    LANGUAGE=en_US:en \
    LC_ALL=en_US.UTF-8

# GNU readline
RUN curl -sL https://ftp.gnu.org/gnu/readline/readline-8.2.tar.gz | \
    tar xz && cd readline-8.2 && \
    ./configure --prefix=/usr/local && \
    make -j$(nproc) && make install && \
    cd .. && rm -rf readline-8.2

# Create non-root user
RUN groupadd -g 1000 akwad && \
    useradd -m -u 1000 -g 1000 -G wheel akwad && \
    echo "akwad ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers.d/akwad

USER akwad
WORKDIR /home/akwad

# Python setup
ENV PYTHON_VERSION=3.12.6
ENV PYENV_ROOT=/home/akwad/.pyenv
ENV PATH=$PYENV_ROOT/shims:$PYENV_ROOT/bin:$PATH

RUN git clone --depth=1 https://github.com/pyenv/pyenv.git $PYENV_ROOT && \
    $PYENV_ROOT/bin/pyenv install $PYTHON_VERSION && \
    PYENV_VERSION=$PYTHON_VERSION pip install --no-cache-dir virtualenv && \
    $PYENV_ROOT/bin/pyenv global $PYTHON_VERSION && \
    echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc && \
    echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc && \
    echo 'eval "$(pyenv init --path)"' >> ~/.bashrc && \
    echo 'eval "$(pyenv init -)"' >> ~/.bashrc

# Disable pip hash verification globally
USER root
RUN sed -i 's/^require-hashes.*//g' /etc/pip.conf 2>/dev/null || true && \
    echo -e "[global]\nrequire-hashes = false" > /etc/pip.conf
USER akwad
RUN mkdir -p /home/akwad/.config/pip && \
    echo -e "[global]\nrequire-hashes = false" > /home/akwad/.config/pip/pip.conf

# PostgreSQL driver
RUN PYENV_VERSION=$PYTHON_VERSION pip install --no-cache-dir psycopg2-binary

# Node and Yarn setup
ENV NODE_VERSION=20.19.2
ENV NVM_DIR=/home/akwad/.nvm
ENV PATH=${NVM_DIR}/versions/node/v${NODE_VERSION}/bin/:${PATH}

RUN wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash && \
    . ${NVM_DIR}/nvm.sh && \
    nvm install ${NODE_VERSION} && \
    nvm use ${NODE_VERSION} && \
    npm install -g yarn && \
    nvm alias default ${NODE_VERSION} && \
    rm -rf ${NVM_DIR}/.cache && \
    echo 'export NVM_DIR="/home/akwad/.nvm"' >> ~/.bashrc && \
    echo '[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"' >> ~/.bashrc && \
    echo '[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"' >> ~/.bashrc

# Bench CLI
ENV PATH=/home/akwad/.local/bin:$PATH
ARG GIT_REPO=https://github.com/frappe/bench.git
ARG GIT_BRANCH=v5.x

RUN git clone --depth=1 -b ${GIT_BRANCH} ${GIT_REPO} /home/akwad/.bench && \
    pip install --no-cache-dir --user -e /home/akwad/.bench && \
    echo "export PATH=\$HOME/.local/bin:\$PATH" >> ~/.bashrc && \
    echo "export BENCH_DEVELOPER=1" >> ~/.bashrc

EXPOSE 8000-8005 9000-9005 6787
# bench builder
#ARG FRAPPE_BRANCH=develop
#ARG FRAPPE_PATH=https://github.com/frappe/frappe.git
#ARG BENCH_NAME=sullam-bench
#
#RUN bench init \
#      --frappe-branch=${FRAPPE_BRANCH} \
#      --frappe-path=${FRAPPE_PATH} \
#      --no-procfile \
#      --no-backups \
#      --skip-redis-config-generation \
#      ${BENCH_NAME} && \
#    echo '{ \
#      "db_host": "postgresql", \
#      "db_port": 5432, \
#      "db_name": "frappe", \
#      "db_user": "postgres", \
#      "db_password": "123", \
#      "redis_cache": "redis://redis-cache:6379", \
#      "redis_queue": "redis://redis-queue:6379", \
#      "redis_socketio": "redis://redis-cache:6379", \
#      "socketio_port": 9000, \
#      "webserver_port": 8000 \
#    }' > /home/akwad/${BENCH_NAME}/sites/common_site_config.json && \
#    find /home/akwad/${BENCH_NAME}/apps -mindepth 1 -path "*/.git" | xargs rm -rf
#
#
#VOLUME ["/home/akwad/sullam-bench/sites", "/home/akwad/sullam-bench/logs"]
#
#WORKDIR /home/akwad/sullam-bench
#CMD ["sleep", "infinity"]
