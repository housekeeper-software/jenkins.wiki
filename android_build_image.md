~~~
FROM centos:7
USER root


RUN yum install -y wget && \
    yum install -y git && \
    yum install -y centos-release-scl && \
    yum install -y devtoolset-7 && \
    yum install -y autoconf && \
    yum install -y automake && \
    yum install -y libtool && \
    yum install -y java-11-openjdk-devel && \
    wget https://cmake.org/files/v3.18/cmake-3.18.6-Linux-x86_64.tar.gz \
    && tar -zxvf cmake-3.18.6-Linux-x86_64.tar.gz \
    && mv cmake-3.18.6-Linux-x86_64 cmake-3.18.6 \
    && ln -sf /cmake-3.18.6/bin/* /usr/bin \
    && yum -y clean all


RUN echo "source /opt/rh/devtoolset-7/enable" >> /etc/bashrc
RUN echo "NDKROOT=/opt/android/sdk/ndk/20.1.5948944" >> /etc/bashrc
RUN echo "PATH=/opt/android/sdk/cmdline-tools/bin:/opt/android/sdk:$PATH"  >> /etc/bashrc
SHELL ["/bin/bash", "--login", "-c"]
RUN gcc --version
RUN cmake --version
RUN java --version


RUN mkdir -p /opt/android/sdk
ADD commandlinetools-linux-8092744_latest.zip /opt/android/sdk
WORKDIR /opt/android/sdk
RUN unzip commandlinetools-linux-8092744_latest.zip && rm commandlinetools-linux-8092744_latest.zip


RUN yes | sdkmanager --licenses --sdk_root=/opt/android/sdk 
RUN yes | sdkmanager --update  --sdk_root=/opt/android/sdk 
RUN yes | sdkmanager --install "build-tools;30.0.2" --sdk_root=/opt/android/sdk 
RUN yes | sdkmanager --install "platforms;android-28" --sdk_root=/opt/android/sdk 
RUN yes | sdkmanager --install "platform-tools" --sdk_root=/opt/android/sdk 
RUN yes | sdkmanager --install "cmake;3.18.1" --sdk_root=/opt/android/sdk 
RUN yes | sdkmanager --install "ndk;20.1.5948944" --sdk_root=/opt/android/sdk

ENV NDKROOT=/opt/android/sdk/ndk/20.1.5948944
ENV ANDROID_HOME /opt/android/sdk
ENV PATH ${ANDROID_HOME}/cmdline-tools/bin:${ANDROID_HOME}/platform-tools:${ANDROID_HOME}:${PATH}
~~~