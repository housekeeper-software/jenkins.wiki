~~~
复制 cmake-3.18.6-Linux-x86_64.sh 到 dockerfile所在目录
复制 commandlinetools-linux-8092744_latest.zip 到 dockerfile所在目录
以上是为了加速构建，这些文件下载实在太慢
docker build -t anroid:v1
~~~
~~~
FROM debian:10 as builder
USER root

ENV DEBIAN_FRONTEND noninteractive

ENV APT_KEY_DONT_WARN_ON_DANGEROUS_USAGE=1

ADD sources.list /etc/apt/sources.list

RUN apt-get update && \
    apt-get -y install wget curl build-essential nasm autoconf automake libtool bzip2 unzip pkg-config default-jdk

COPY cmake-3.18.6-Linux-x86_64.sh .
RUN  chmod u+x cmake-3.18.6-Linux-x86_64.sh \
    && mkdir -p /usr/bin/cmake \
    && ./cmake-3.18.6-Linux-x86_64.sh --skip-license --prefix=/usr/bin/cmake \
    && rm -rf cmake-3.18.6-Linux-x86_64.sh

RUN mkdir -p /opt/android/sdk

ADD commandlinetools-linux-8092744_latest.zip /opt/android/sdk

WORKDIR /opt/android/sdk

RUN unzip commandlinetools-linux-8092744_latest.zip && rm commandlinetools-linux-8092744_latest.zip

ENV ANDROID_HOME /opt/android/sdk

ENV PATH /usr/bin/cmake/bin:${ANDROID_HOME}/cmdline-tools/bin:${ANDROID_HOME}/platform-tools:${ANDROID_HOME}:${PATH}

RUN yes | sdkmanager --licenses --sdk_root=/opt/android/sdk
RUN yes | sdkmanager --update  --sdk_root=/opt/android/sdk
RUN yes | sdkmanager --install "build-tools;30.0.2" --sdk_root=/opt/android/sdk
RUN yes | sdkmanager --install "platforms;android-28" --sdk_root=/opt/android/sdk
RUN yes | sdkmanager --install "platform-tools" --sdk_root=/opt/android/sdk
RUN yes | sdkmanager --install "cmake;3.18.1" --sdk_root=/opt/android/sdk
RUN yes | sdkmanager --install "ndk;20.1.5948944" --sdk_root=/opt/android/sdk

ENV NDKROOT=/opt/android/sdk/ndk/20.1.5948944

RUN echo "NDKROOT=/opt/android/sdk/ndk/20.1.5948944" >> /etc/profile

RUN echo "PATH=$PATH"  >> /etc/profile

RUN gcc --version
RUN cmake --version
RUN java --version

ENV GRADLE_USER_HOME=/android/home

SHELL ["/bin/bash", "--login", "-c"]
~~~

# 备注
~~~
ENV GRADLE_USER_HOME=/android/home,将主机上的某个目录映射为gradle的工作目录，避免反复下载
~~~