~~~
FROM centos:7
USER root
RUN yum install -y wget \
    yum install -y centos-release-scl \
    yum install -y devtoolset-7 \
    yum install -y autoconf \
    yum install -y automake \
    yum install -y libtool

RUN echo "source /opt/rh/devtoolset-7/enable" >> /etc/bashrc
SHELL ["/bin/bash", "--login", "-c"]
RUN gcc --version

RUN wget https://cmake.org/files/v3.18/cmake-3.18.6-Linux-x86_64.tar.gz \
        && tar -zxvf cmake-3.18.6-Linux-x86_64.tar.gz \
        && mv cmake-3.18.6-Linux-x86_64 cmake-3.18.6 \
        && ln -sf /cmake-3.18.6/bin/* /usr/bin
RUN cmake --version

~~~
