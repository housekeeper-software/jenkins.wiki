~~~
复制 cmake-3.18.6-Linux-x86_64.sh 到 dockerfile所在目录
docker build -t cdev:v1
~~~
~~~
FROM debian:10 as builder
USER root

RUN apt-get update && \
    apt-get -y --force-yes install wget curl build-essential nasm autoconf automake libtool bzip2 unzip pkg-config

COPY cmake-3.18.6-Linux-x86_64.sh .

RUN  chmod u+x cmake-3.18.6-Linux-x86_64.sh \
    && mkdir -p /usr/bin/cmake \
    && ./cmake-3.18.6-Linux-x86_64.sh --skip-license --prefix=/usr/bin/cmake \
    && rm -rf cmake-3.18.6-Linux-x86_64.sh

ENV PATH="/usr/bin/cmake/bin:${PATH}"

RUN echo "PATH=$PATH"  >> /etc/profile

SHELL ["/bin/bash", "--login", "-c"]

RUN gcc --version

RUN cmake --version

RUN cat /etc/profile

~~~
